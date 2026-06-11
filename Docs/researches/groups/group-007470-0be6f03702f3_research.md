## `sources/perfetto/infra/perfetto.dev/build.js`
- Purpose: local docs-site build/serve entrypoint for `perfetto.dev`; validates build deps, runs `gn` + `ninja site`, optionally watches source trees and serves `out/.../site` over HTTP.
- Important symbols: `cfg` carries CLI/runtime state; `ninjaBuild()` generates with `enable_perfetto_site=true`; `startServer()` serves `cfg.outDir/site`; `watchDir()` wires rebuild-on-change; `exec()` centralizes `spawnSync` with exit checking.
- Dependencies: Node core modules plus `argparse`; external repo tools `tools/install-build-deps`, `tools/gn`, `tools/ninja`.
- Integration role: developer workflow companion to Cloud Build; watch set shows site generation depends on `docs`, `protos`, `python`, and trace-processor table sources.
- Risks: `ensureDir(..., clean=true)` wipes the output dir up front; `fs.watch(..., {recursive:true})` is platform-sensitive; watcher rebuilds synchronously on every change with no debounce; local server only maps a few MIME types and otherwise defaults to `text/html`.
- Study notes: the deps filter intentionally excludes the full UI/Wasm toolchain; serving path traversal is blocked via `path.relative()`.

## `sources/perfetto/infra/perfetto.dev/cloud_build_entrypoint.sh`
- Purpose: Cloud Build shell entrypoint for the docs site.
- Important configuration: runs from `/workspace`, verifies checkout SHA, installs a reduced dependency set with `tools/install-build-deps --ui --filter=nodejs --filter=gn --filter=ninja --filter=pnpm`, then delegates to `infra/perfetto.dev/deploy`.
- Integration role: production CI wrapper around the same toolchain `build.js` expects, but leaves actual build/deploy logic to `deploy`.
- Risks: assumes Cloud Build shallow clone layout and that `deploy` exists and is executable; `set -exu` makes missing env/paths fail hard.
- Study notes: comments explicitly distinguish this site from the Perfetto UI build because no Wasm toolchain is required.

## `sources/perfetto/infra/perfetto.dev/cloudbuild.yaml`
- Purpose: Cloud Build trigger config for the docs site.
- Important configuration: one step uses container `europe-docker.pkg.dev/perfetto-ui/builder/perfetto-ui-builder` and runs `infra/perfetto.dev/cloud_build_entrypoint.sh`; timeout is `900s`.
- Integration role: binds repo changes to the shared builder image used by Perfetto infrastructure.
- Risks: config must be manually mirrored into Cloud Console trigger YAML per comment, so repo and trigger can drift.

## `sources/perfetto/infra/perfetto.dev/package.json`
- Purpose: npm manifest for the `perfetto.dev` site tooling.
- Important dependencies: runtime `mermaid`, `sass`, `yargs`; dev-time `argparse`, `ejs`, `fs-extra`, `highlight.js`, `marked`, `node-watch`, `protobufjs`.
- Integration role: supports markdown rendering, template expansion, proto/SQL/reference generation, asset compilation, and optional diagram rendering.
- Risks: no `scripts` or `engines` field, so build entrypoints live outside npm conventions; `main: "main.js"` appears unused in the visible subset.
- Study notes: both `argparse` and `yargs` are used in different scripts.

## `sources/perfetto/infra/perfetto.dev/pnpm-lock.yaml`
- Purpose: pinned dependency graph for the docs site toolchain.
- Important details: top-level packages match `package.json`; transitive tree is large because `mermaid` brings D3, Cytoscape, KaTeX, DOMPurify, and a newer `marked@16`, while the site renderer separately pins `marked@4`.
- Integration role: reproducible Node environment for local and CI docs generation.
- Risks: multiple major versions of the same library are present (`marked`, `commander`, `confbox`, `pkg-types`, `d3-array`, etc.); several deps require newer Node versions than older site scripts suggest, but the manifest does not declare an engine floor.
- Study notes: optional native watcher packages (`@parcel/watcher*`) and Sass watcher support show the toolchain expects reasonably modern Node installs.

## `sources/perfetto/infra/perfetto.dev/src/assets/script.js`
- Purpose: client-side behavior for the docs site and homepage: nav filtering, TOC generation/highlighting, Mermaid loading, search UI, tabs, redirects, mobile menu, and a Chinese translation banner.
- Important symbols: `updateNav()` builds audience chips from `tag-*` classes and persists state in `sessionStorage`; `updateTOC()` derives right-side TOC from heading anchors; `initMermaid()` lazy-loads `/assets/mermaid.min.js`; `setupSearch()` queries Google Custom Search; `legacyRedirectMap` and `redirectMap` preserve old URLs.
- Dependencies: DOM APIs, `ResizeObserver`, `fetch`, `sessionStorage`/`localStorage`, global `mermaid` after lazy load.
- Integration role: tightly coupled to markdown output and CSS classes from `markdown_render.js`, `template_*.html`, and `style.scss`.
- Risks: Google API key is exposed client-side; search debounce is one-shot rather than reset-on-keypress; no fetch error handling; nav state keys depend on `innerHTML`; redirect logic is client-side only.
- Study notes: current-page visibility overrides audience filtering so the sidebar never hides the active doc; Mermaid runs with `securityLevel: "loose"` to allow in-page links.

## `sources/perfetto/infra/perfetto.dev/src/assets/style.scss`
- Purpose: primary stylesheet for homepage and docs pages.
- Important configuration: root CSS variables define colors/layout/animation gates; `.docs` uses a three-column grid (`nav`, `doc`, `toc`); `.audience-filter`, `.compressible`, `.tab-box`, `.callout`, `.cn-docs-banner` map directly to JS-generated markup/classes.
- Dependencies: Sass nesting/mixins, Google fonts declared in templates, JS-set `--anim-enabled`.
- Integration role: visual contract for `script.js` behaviors and EJS/markdown-generated structure.
- Risks: behavior depends on exact class names and DOM depth; many transitions assume JS sets classes like `expanded`, `compressed`, `selected`; mobile nav behavior is partly hidden until JS toggles `after_first_click`.
- Study notes: TOC/nav responsiveness is controlled entirely in CSS once JS has generated anchors and classes; docs pages restyle footer separately from homepage.

## `sources/perfetto/infra/perfetto.dev/src/gen_proto_reference.js`
- Purpose: generate Markdown API/reference docs from protobuf schemas.
- Important symbols: `escapeCommentCommon()` strips `next id`/`TODO(...)` lines and converts `|x|` to code spans; `genType()` walks `protobufjs` reflection objects and emits headings/tables; `visited` deduplicates nested/resolved types; `resolvePath` handles root proto vs imported protos differently.
- Dependencies: `protobufjs`, `yargs`, Node `fs`/`path`.
- Integration role: build-time generator for `/docs/reference/...autogen` pages; special-cases `TraceConfig` links to a dedicated page instead of inlining its whole graph.
- Risks: global `visited` means one process invocation is single-document oriented; comment cleanup is heuristic; output only follows referenced subtypes, not every type in a file.
- Study notes: explicit anchors use fully-qualified proto names, which matches later markdown heading/link expectations.

## `sources/perfetto/infra/perfetto.dev/src/gen_sql_tables_reference.js`
- Purpose: generate Markdown reference docs and Mermaid relationship graphs from JSON descriptions of trace-processor SQL tables.
- Important symbols: `tableToMarkdown()` emits table inheritance and column docs; `genLink()` anchors by SQL table name; graph generation groups tables by `tablegroup`, adds inheritance edges and join/reference edges.
- Dependencies: `yargs`, Node `fs`; input is pre-generated JSON from C++ tooling outside this subset.
- Integration role: transforms schema-extraction output into docs-site reference content.
- Risks: assumes JSON shape and parent references are valid; markdown escaping is minimal; cyclic parent chains would loop indefinitely.
- Study notes: group ordering is customized so `Tracks`, `Events`, then `Misc` sort first.

## `sources/perfetto/infra/perfetto.dev/src/gen_stats_reference.js`
- Purpose: generate Markdown docs for trace-processor stats from C/C++ macro tables in header files.
- Important symbols: `parseTablesInCppFile()` regex-matches `F(...)` macro rows; `trimQuotes()` extracts quoted comment fragments; `tableToMarkdown()` emits an HTML table with stable row ids.
- Dependencies: `yargs`, Node `fs`.
- Integration role: build-time bridge from C++ macro definitions to human-readable docs.
- Risks: parser is brittle to formatting/macros changing shape; malformed quoted strings become `null`; output is HTML-in-Markdown rather than pure markdown tables.
- Study notes: supports multiple `-i` inputs and concatenates all parsed rows.

## `sources/perfetto/infra/perfetto.dev/src/gen_stdlib_docs_md.py`
- Purpose: generate rich Markdown documentation for the PerfettoSQL standard library from JSON metadata.
- Important symbols/configuration: `INTRODUCTION` injects explanatory markdown plus inline CSS/JS for collapsible modules and tag filters; `_build_dependency_maps()` and `_generate_dependency_graph()` build Mermaid include/dependent graphs; `ModuleMd` renders public views/tables/functions/table functions/macros; `PackageMd` groups modules by package.
- Dependencies: Python stdlib (`argparse`, `json`, `html`, `collections`, typing); input JSON schema must provide packages/modules/artifacts/tags/includes.
- Integration role: docs generator for the SQL stdlib, including interactive filtering and cross-module dependency visualization.
- Risks: `packages.pop('prelude')` assumes a non-empty prelude package exists; filtering only shows modules with public artifacts; inline JS/CSS couples this output to site markdown rendering and Mermaid support.
- Study notes: all prelude modules are merged into one synthetic `prelude` module; `deprecated` and `common` packages are intentionally suppressed.

## `sources/perfetto/infra/perfetto.dev/src/gen_ui_reference.js`
- Purpose: trivial generator that wraps a TypeScript public UI API file in a fenced code block.
- Important symbols: reads `-i`, writes `-o`, emits ````` + raw file contents + ````` with no parsing.
- Dependencies: `yargs`, Node `fs`; `path` and `PROJECT_ROOT` are present but unused in visible logic.
- Integration role: exposes raw `ui/src/public/index.ts` as reference content instead of generating structured API docs.
- Risks: no semantic extraction, no dead-linking, no syntax highlighting language tag, and unused variables suggest a deliberately minimal or incomplete tool.
- Study notes: this is documentation-by-source-dump.

## `sources/perfetto/infra/perfetto.dev/src/markdown_render.js`
- Purpose: render markdown into site HTML with Perfetto-specific link rules, syntax highlighting, callouts, tabs, image copying, and dead-link checks.
- Important symbols: `hrefInDocs()` normalizes doc-relative links; `assertNoDeadLink()` validates local targets except `.autogen`; `renderHeading()` adds anchors and page title; `renderLink()` rewrites `/docs/...` links and `/src`/repo-root paths to Chromium Source; `renderCode()` handles Mermaid vs highlighted code; `renderListItem()` hoists trailing `{.tag-*}` annotations onto `<li>` classes; `renderHtml()` implements custom `<?tabs>` blocks.
- Dependencies: `ejs`, `marked`, `fs-extra`, `highlight.js`, `yargs`, Node `path`.
- Integration role: core site renderer shared by docs pages and nav generation; feeds EJS templates and copies referenced images into output.
- Risks: `curDocDir` is assigned without declaration, creating a global; tab rendering wraps rendered HTML inside `<p>` tags, which can nest block content oddly; link policy forbids `../` and will hard-fail the build.
- Study notes: source links are validated locally before being redirected to Chromium Source, so repo-relative docs can reference code paths safely.

## `sources/perfetto/infra/perfetto.dev/src/template_footer.html`
- Purpose: shared footer partial.
- Important content: docs pages show a license notice block; homepage shows a small link list for CC BY and Privacy.
- Integration role: included by both index and markdown templates; CSS switches presentation based on `.docs`.
- Risks: content is static HTML, so legal text changes require template edits rather than data/config changes.

## `sources/perfetto/infra/perfetto.dev/src/template_header.html`
- Purpose: shared HTML `<head>` and top navigation partial.
- Important configuration: sets canonical URL from `fileName`, loads Google fonts/icons, includes `/assets/style.css`, `/assets/tomorrow-night.css`, and `/assets/script.js`; nav varies between homepage and docs pages.
- Dependencies: EJS locals `title`, `fileName`.
- Integration role: establishes the DOM structure expected by `script.js` (`.site-header`, `.menu`, `#search`, nav links).
- Risks: viewport disables user scaling; external font/CDN dependencies are hard-coded; docs/home branching is path-based.
- Study notes: the search container only exists on `/docs/*`, matching JS guards.

## `sources/perfetto/infra/perfetto.dev/src/template_index.html`
- Purpose: homepage EJS template.
- Important structure: hero banner, four highlight tiles, four feature sections, CTA buttons to docs/UI.
- Dependencies: shared header/footer partials and asset images under `/assets`.
- Integration role: landing page counterpart to doc pages; CSS classes map directly to homepage styles in `style.scss`.
- Risks: content and URLs are static; old quickstart URLs in CTAs rely on client-side redirect maps to remain valid.
- Study notes: section ids (`profiling`, `tracing`, `viewer`, `analysis`) back the highlight-anchor links.

## `sources/perfetto/infra/perfetto.dev/src/template_markdown.html`
- Purpose: docs-page EJS template.
- Important structure: three-part `.docs` layout with `<nav class="nav">`, `<main class="doc" data-md-file=...>`, and empty `<section class="toc">` populated by JS.
- Dependencies: EJS locals `nav`, `markdown`, `fileName`; shared header/footer partials.
- Integration role: host template for `markdown_render.js` output and sidebar nav HTML.
- Risks: nav HTML is injected raw; TOC depends entirely on client-side generation.

## `sources/perfetto/infra/ui.perfetto.dev/appengine/app.yaml`
- Purpose: App Engine deployment config for `ui.perfetto.dev`.
- Important configuration: Python 3.13 runtime, `F2` instances, autoscaling tuned by CPU, min/max instances, and `max_concurrent_requests`.
- Integration role: deployment wrapper for the Flask proxy app in `main.py`.
- Risks: min instance count keeps at least one instance warm/costing continuously.

## `sources/perfetto/infra/ui.perfetto.dev/appengine/index.yaml`
- Purpose: App Engine datastore index file placeholder.
- Important content: only `indexes:` with `# AUTOGENERATED`.
- Integration role: required deployment artifact even though the visible app does not define datastore usage.
- Risks: likely stale/empty until datastore features are introduced.

## `sources/perfetto/infra/ui.perfetto.dev/appengine/main.py`
- Purpose: Flask app that serves `ui.perfetto.dev` by proxying assets from a public GCS bucket.
- Important symbols/configuration: `BUCKET_NAME = 'ui.perfetto.dev'`; `version_redirect()` normalizes `/vX.Y.Z` to `/vX.Y.Z/`; `REQ_HEADERS`/`RESP_HEADERS` whitelist proxied headers; `CACHE_CONTROL` vs `CACHE_CONTROL_INDEX_HTML` differentiate cacheability.
- Dependencies: `flask`, `requests`, public GCS endpoint `https://commondatastorage.googleapis.com/`.
- Integration role: thin frontend for static UI artifacts, preserving compression and object metadata while overriding cache policy for entry HTML.
- Risks: no explicit request timeout/retry logic; only GET is supported; any non-200 bucket response is passed through as an abort status.
- Study notes: `req.raw.decode_content = False` preserves gzipped payloads when the client asked for them.

## `sources/perfetto/infra/ui.perfetto.dev/builder/ui_builder_entrypoint.sh`
- Purpose: Cloud Build/Docker entrypoint for building and uploading Perfetto UI channels.
- Important logic: fetches full history from shallow clone, maps `autopush|canary|stable` branches directly to channels and everything else to `release`, then runs `python3 -u ui/release/build_channel.py --channel="$CHANNEL" --upload`.
- Integration role: common builder behavior for mainline, release-branch, and channel deployments.
- Risks: assumes `build_channel.py` handles upload side effects; `git fetch --unshallow` requires network/full-history availability.
- Study notes: release mode intentionally avoids mutating shared root assets per comment.

## `sources/perfetto/infra/ui.perfetto.dev/cloudbuild.yaml`
- Purpose: Cloud Build config for the `autopush` UI channel from `main`.
- Important configuration: runs builder image `/ui_builder_entrypoint.sh autopush`, timeout `3600s`, machine type `E2_HIGHCPU_32`.
- Integration role: mainline UI publishing pipeline.
- Risks: hard-coded performance assumptions in comment can drift as build size changes.

## `sources/perfetto/infra/ui.perfetto.dev/cloudbuild_release.yaml`
- Purpose: Cloud Build config for `canary`, `stable`, and release-branch UI publishing.
- Important configuration: passes `$BRANCH_NAME` into the same builder entrypoint; same timeout and machine type as autopush.
- Integration role: branch-to-channel promotion/release pipeline.
- Risks: channel mapping is delegated to shell logic, so trigger branch naming must stay aligned with script expectations.

## `sources/perfetto/meson.build`
- Purpose: Meson build entry for the Perfetto SDK release artifact, not the full repository.
- Important configuration: errors if `sdk/` is absent; builds static library `perfetto` from `sdk/perfetto.cc` with `-std=c++17`; links threads and Android `log` when applicable; installs `perfetto_trace.proto` and exports `pkgdatadir`.
- Dependencies: Meson `fs` module, C++ compiler, thread library, optional Android log lib.
- Integration role: alternate consumption path for SDK users on release tags.
- Risks: intentionally unusable on non-release checkouts; only one source file is built here, so repo users expecting full Perfetto will be surprised.
- Study notes: `declare_dependency()` exposes both include dirs and installed proto path for downstream consumers.

## `sources/perfetto/protos/perfetto/bigtrace/BUILD.gn`
- Purpose: GN targets for Bigtrace worker/orchestrator protobufs and optional gRPC bindings.
- Important configuration: `perfetto_proto_library("worker_@TYPE@")` and `("orchestrator_@TYPE@")` generate `lite` and `zero` variants from corresponding protos; gRPC targets are gated by `enable_perfetto_grpc`.
- Dependencies: `../trace_processor:@TYPE@` proto deps; `perfetto_grpc_library` when enabled.
- Integration role: build-system wiring for distributed trace-query services.
- Risks: gRPC artifacts only exist when the global feature flag is enabled.

## `sources/perfetto/protos/perfetto/bigtrace/orchestrator.proto`
- Purpose: proto3/gRPC contract for the Bigtrace orchestrator service.
- Important symbols: `service BigtraceOrchestrator` with streaming `Query(BigtraceQueryArgs) returns (stream BigtraceQueryResponse)`; args include `repeated string traces` and optional SQL; response carries optional `trace` plus repeated `QueryResult`.
- Dependencies: imports `trace_processor.proto` for `QueryResult`.
- Integration role: front-door RPC for fan-out querying across multiple traces/workers.
- Risks: `optional` in proto3 requires modern codegen/runtime support; returned `QueryResult` chunks are per-trace but ordering/aggregation semantics live outside this schema.
- Study notes: the stream is at the response-message level, not individual `QueryResult` rows.

## `sources/perfetto/protos/perfetto/bigtrace/worker.proto`
- Purpose: proto3/gRPC contract for individual Bigtrace workers.
- Important symbols: `service BigtraceWorker` with `QueryTrace(BigtraceQueryTraceArgs) returns (BigtraceQueryTraceResponse)`; request carries one trace path plus SQL; response carries optional `trace` and repeated `QueryResult`.
- Dependencies: imports `trace_processor.proto`.
- Integration role: per-trace execution backend underneath the orchestrator.
- Risks: comments describe a streaming response because results may be chunked, but the RPC signature is unary and encodes chunking inside repeated `QueryResult`; that mismatch is worth verifying when reading implementations.
- Study notes: schema shape mirrors orchestrator response but collapses fan-out to a single trace.

## `sources/perfetto/protos/perfetto/common/BUILD.gn`
- Purpose: GN packaging for common/shared Perfetto protos.
- Important configuration: main target builds many descriptors with `lite`, `zero`, and `cpp` generators and depends on `../protovm:@TYPE@`; separate `semantic_type_@TYPE@` target isolates semantic string-filter typing.
- Integration role: foundational proto set consumed by tracing service, config protos, and other subsystems.
- Risks: numeric/schema stability in these protos is broadly ABI-relevant across IPC, trace format, and generated code.

## `sources/perfetto/protos/perfetto/common/android_energy_consumer_descriptor.proto`
- Purpose: describe Android power/energy consumers.
- Important symbols: `AndroidEnergyConsumer` carries id, ordinal, type, name; `AndroidEnergyConsumerDescriptor` repeats those entries.
- Integration role: metadata schema for power/energy reporting, likely cross-linking with energy breakdown packets via `energy_consumer_id`.
- Risks: ids and ordinals must stay semantically aligned with Android power HAL output.

## `sources/perfetto/protos/perfetto/common/android_log_constants.proto`
- Purpose: shared enums for Android log buffers and priorities.
- Important symbols: `AndroidLogId`, `AndroidLogPriority`.
- Integration role: imported by logging config/data protos so code and config share stable numeric values.
- Risks: enum numbers are protocol-stable and must match Android `android/log.h` expectations.

## `sources/perfetto/protos/perfetto/common/builtin_clock.proto`
- Purpose: canonical enum for built-in clock domains in Perfetto traces.
- Important symbols: `BuiltinClock` values for realtime/monotonic/boottime/TSC/perf/trace-file, with `reserved 7, 8` and `BUILTIN_CLOCK_MAX_ID = 63`.
- Integration role: trace timestamp interpretation and clock snapshot conversion logic.
- Risks: comments describe nontrivial fallback behavior for trace time clock selection; numeric ids are format-critical.
- Study notes: `TRACE_FILE` is the documented default synthetic trace timeline, not merely a transport detail.

## `sources/perfetto/protos/perfetto/common/commit_data_request.proto`
- Purpose: IPC schema for producers committing shared-memory trace chunks and patches to the tracing service.
- Important symbols: `ChunksToMove`, `ChunkToPatch`, nested `Patch`, `flush_request_id`.
- Dependencies: shared-memory buffer/chunk ABI described in comments, including emulation mode for non-shmem transports.
- Integration role: core producer-to-service data path for trace payload movement and out-of-band patching.
- Risks: highly stateful semantics; `chunk_incomplete` only applies in shmem emulation; comments document versioned behavior and ordering guarantees (`chunks_to_move` before `chunks_to_patch`).
- Study notes: this is protocol surface, not just trace content schema, so compatibility is especially sensitive.

## `sources/perfetto/protos/perfetto/common/data_source_descriptor.proto`
- Purpose: producer-advertised capability/metadata schema for trace data sources.
- Important symbols: `DataSourceDescriptor` fields for name/id, start/stop acks, incremental-state clear handling, `no_flush`, `protovm_program`, and lazy descriptors for GPU/track-event/ftrace capabilities.
- Dependencies: imports `ftrace_descriptor.proto`, `gpu_counter_descriptor.proto`, `track_event_descriptor.proto`, `vm_program.proto`.
- Integration role: registration-time contract between producers and tracing service, and source of queryable capability metadata.
- Risks: many fields are version-gated in comments; `protovm_program` implies service-side packet patch processing and version hashing.
- Study notes: `id` is producer-local, not global.

## `sources/perfetto/protos/perfetto/common/descriptor.proto`
- Purpose: Perfetto-local subset of protobuf descriptor schema.
- Important symbols: `FileDescriptorSet`, `FileDescriptorProto`, `DescriptorProto`, `FieldDescriptorProto`, `EnumDescriptorProto`, `UninterpretedOption`, options messages, reserved ranges/names.
- Integration role: internal proto introspection/description without depending on the full upstream `google/protobuf/descriptor.proto`.
- Risks: comments explicitly say this is a subset; consumers cannot assume the full upstream descriptor surface exists.
- Study notes: extension and reserved-field support are preserved where needed for schema-aware tooling.

## `sources/perfetto/protos/perfetto/common/ftrace_descriptor.proto`
- Purpose: advertise available atrace categories.
- Important symbols: `FtraceDescriptor.AtraceCategory` and repeated `atrace_categories`.
- Integration role: capability/query surface for tools like Traceur via `perfetto --query`.
- Risks: simple schema, but names/descriptions become user-facing configuration vocabulary.

## `sources/perfetto/protos/perfetto/common/gpu_counter_descriptor.proto`
- Purpose: rich descriptor schema for GPU counters, groups, units, blocks, and sampling capabilities.
- Important symbols: `GpuCounterSpec` with `peak_value` oneof, units arrays, default-selection flag, fixed `GpuCounterGroup` enum, `ValueDirection`, `GpuCounterBlock`, custom `GpuCounterGroupSpec`, `MeasureUnit`.
- Integration role: lets producers describe counters in a way trace processor/UI can group, label, scale, and plot correctly.
- Risks: `value_direction` changes how samples are drawn over time; custom `group_id` can also override fixed-group display metadata; numeric ids for counters/groups/blocks must remain coherent across emitted samples.
- Study notes: this proto is both schema and rendering contract for the UI.

## `sources/perfetto/protos/perfetto/common/interceptor_descriptor.proto`
- Purpose: configuration/descriptor schema for data source interceptors.
- Important symbols: `InterceptorDescriptor.name`.
- Integration role: lightweight identification of interceptor implementations such as `"console"` or `"etw"`.
- Risks: minimal schema leaves behavior entirely to external code/config.

## `sources/perfetto/protos/perfetto/common/observable_events.proto`
- Purpose: notification schema for observable tracing-service events.
- Important symbols: `ObservableEvents.Type`, `DataSourceInstanceState`, `DataSourceInstanceStateChange`, `CloneTriggerHit`.
- Integration role: payload for `ConsumerPort.ObserveEvents()` and advertised capability in `TracingServiceCapabilities`.
- Risks: comments mention OR-flag-like internal use while enum values are still fixed protocol numbers; versioned event meanings matter for client compatibility.
- Study notes: `TYPE_ALL_DATA_SOURCES_STARTED` is synchronization-oriented, not just informational.

## `sources/perfetto/protos/perfetto/common/perf_events.proto`
- Purpose: schema for configuring Linux perf event sampling/counting.
- Important symbols: `PerfEvents.Timebase` with interval oneof (`frequency`/`period`/`poll_period_ms`) and event oneof (`counter`/`tracepoint`/`raw_event`); `Counter`, `Tracepoint`, `RawEvent`, `PerfClock`, `EventModifier`; top-level `FollowerEvent`.
- Integration role: data-source config surface for perf-based profiling and hardware/software counter collection.
- Risks: raw events are hardware-specific; polling mode is incompatible with some richer sampling features; sampling rates may be kernel-throttled despite requested values.
- Study notes: comments are unusually operational and clarify how this maps to `perf record` vs `perf stat -I`.

## `sources/perfetto/protos/perfetto/common/protolog_common.proto`
- Purpose: shared enum for ProtoLog levels.
- Important symbols: `ProtoLogLevel` values from `DEBUG` through `WTF`.
- Integration role: common vocabulary across protolog-related configs/events.
- Risks: stable numeric mapping matters if logs are serialized/stored across components.

## `sources/perfetto/protos/perfetto/common/semantic_type.proto`
- Purpose: annotate string fields with semantic filter categories.
- Important symbols: `SemanticType` enum with `ATRACE`, `JOB`, `WAKELOCK`.
- Integration role: feeds the proto field filtering system described in the linked RFC.
- Risks: small enum today, but downstream filters must handle unknown/new values safely.
- Study notes: comments frame this as a filtering hint, not a display label.

## `sources/perfetto/protos/perfetto/common/sys_stats_counters.proto`
- Purpose: canonical enums for Linux `/proc/meminfo` and `/proc/vmstat` counters.
- Important symbols: `MeminfoCounters`, `VmstatCounters` with extensive numeric catalogues.
- Integration role: shared mapping between parsed kernel stats and trace representation; comment calls out corresponding `sys_stats_counters.h`.
- Risks: enum numbering is effectively ABI for parser/output consumers; additions must stay synchronized with code that turns these enums into strings.
- Study notes: this file is mostly data, but it encodes a large compatibility surface.

## `sources/perfetto/protos/perfetto/common/system_info.proto`
- Purpose: trace metadata about host/device/system environment.
- Important symbols: `Utsname`; `SystemInfo` fields for Android build/manufacturer/SoC/storage/RAM/serial console, tracing service version, SDK version, page size, CPU count, timezone, `system_ram_bytes`.
- Integration role: emitted metadata for diagnostics, environment labeling, and potentially UI/analysis surfaces.
- Risks: many fields are version-gated in comments; `hz` is documented as not serialized as of v44, so readers should not assume presence.
- Study notes: comments distinguish host vs guest SoC and note Linux/Android-specific provenance.

## `sources/perfetto/protos/perfetto/common/trace_attributes.proto`
- Purpose: attach arbitrary key/value metadata to a trace.
- Important symbols: `TraceAttributes.Attribute` with `key` and oneof `long_value`/`string_value`; repeated `attribute`.
- Integration role: user-visible in Perfetto UI Overview and queryable through `metadata` rows prefixed with `trace_attribute.`.
- Risks: duplicate keys are last-write-wins; free-form keys create naming-discipline requirements outside the schema.
- Study notes: comments show this is intended as a lightweight extensibility point rather than a rigid typed descriptor.

## `sources/perfetto/protos/perfetto/common/trace_stats.proto`
- Purpose: detailed statistics about tracing-service internals and buffer behavior.
- Important symbols: `TraceStats.BufferStats`, `WriterStats`, `FilterStats`, `ShadowBufferStats`, flush outcome enum, global counts for producers/sessions/buffers.
- Integration role: diagnostic/health telemetry embedded in traces or query results for service behavior analysis.
- Risks: semantics are subtle and versioned; many counters distinguish mid-trace vs final state, padding vs payload, V1/V2 shadow comparison, and service-discarded vs buffer-overwritten loss.
- Study notes: comments explain how to derive current buffer utilization and histogram bucket semantics, which are easy to misuse if skimmed.

## `sources/perfetto/protos/perfetto/common/tracing_service_capabilities.proto`
- Purpose: advertise tracing-service feature support to clients.
- Important symbols: `has_query_capabilities`, repeated `observable_events`, `has_trace_config_output_path`, `has_clone_session`.
- Dependencies: imports `observable_events.proto`.
- Integration role: compatibility negotiation surface for consumer clients talking to old/new services.
- Risks: `has_query_capabilities` is partly a sentinel for “older service returned empty message”, so absence has special meaning.

## `sources/perfetto/protos/perfetto/common/tracing_service_state.proto`
- Purpose: report live tracing-service state, connected producers/data sources, and tracing sessions.
- Important symbols: nested `Producer`, `DataSource`, `TracingSession`; top-level repeated collections plus aggregate counts and `supports_tracing_sessions`.
- Dependencies: imports `data_source_descriptor.proto`.
- Integration role: backing schema for service introspection APIs like `QueryServiceState()`.
- Risks: visibility is caller-UID-sensitive per comments; many fields are diagnostic strings rather than strict machine contracts.
- Study notes: machine-id/name fields show this schema now covers multi-machine tracing via relays.

## `sources/perfetto/protos/perfetto/common/track_event_descriptor.proto`
- Purpose: advertise available track-event categories.
- Important symbols: `TrackEventCategory` with `name`, `description`, `tags`; `TrackEventDescriptor.available_categories`.
- Integration role: producer capability metadata for category discovery/filtering.
- Risks: category/tag strings are user-facing and likely feed config UIs.

## `sources/perfetto/protos/perfetto/config/BUILD.gn`
- Purpose: top-level GN target for core tracing config protos.
- Important configuration: depends on many config subpackages plus `common` and `semantic_type`; sources include Chrome, ETW, interceptor, stress/test, and main `trace_config.proto`; generates descriptor `config.descriptor` rooted at `trace_config.proto`.
- Integration role: central schema bundle for trace configuration across platforms and subsystems.
- Risks: descriptor generation visibility is restricted to `src/proto_utils:gen_cc_config_descriptor`, so some consumers depend on GN-level access control.

## `sources/perfetto/protos/perfetto/config/android/BUILD.gn`
- Purpose: GN target for Android-specific trace config protos.
- Important configuration: depends on `../../common:@TYPE@`; bundles Android configs such as log, polled state, input events, protolog, SurfaceFlinger, packages/users, modem, etc.
- Integration role: Android submodule of the broader `config` proto tree.
- Risks: adding/removing Android data sources requires updating both this manifest and higher-level config dependencies.

## `sources/perfetto/protos/perfetto/config/android/android_aflags_config.proto`
- Purpose: config schema for the `android.aflags` data source.
- Important symbols: `AndroidAflagsConfig.poll_ms`.
- Integration role: controls snapshot vs periodic capture of Android `aconfig` flags.
- Risks: comments warn each poll is expensive and require `poll_ms > 1000` if periodic, so aggressive polling is a correctness/perf hazard.
- Study notes: absent or zero means capture once at trace start.

## `sources/perfetto/protos/perfetto/config/android/android_game_intervention_list_config.proto`
- Purpose: config schema for collecting game modes/interventions on Android.
- Important symbols: repeated `package_name_filter`.
- Integration role: narrows emitted package coverage for this data source.
- Risks: exact-match filtering only; empty list means capture all packages.

## `sources/perfetto/protos/perfetto/config/android/android_input_event_config.proto`
- Purpose: privacy-sensitive config schema for Android input-event tracing.
- Important symbols: `TraceMode`, `TraceLevel`, nested `TraceRule` with package/secure/IME matchers, and booleans for dispatcher input events, window dispatch, and evdev events.
- Integration role: policy layer deciding whether input events are omitted, redacted, or fully recorded.
- Risks: comments explicitly warn about severe privacy consequences, especially `TRACE_MODE_TRACE_ALL` and matcher misuse when events target multiple apps; only usable on debuggable builds.
- Study notes: rules are evaluated in order and the first match wins; package matcher semantics (`match_all` vs `match_any`) are easy to misread.

## `sources/perfetto/protos/perfetto/config/android/android_log_config.proto`
- Purpose: config schema for Android logcat collection.
- Important symbols: repeated `log_ids`, `min_prio`, `filter_tags`, `preserve_log_buffer`; field `2` is reserved.
- Dependencies: imports `android_log_constants.proto`.
- Integration role: controls which log buffers/tags/priorities enter a trace.
- Risks: preserving the preexisting log buffer changes trace scope materially and may increase sensitive-data exposure.

## `sources/perfetto/protos/perfetto/config/android/android_polled_state_config.proto`
- Purpose: legacy config schema for polling Android display state.
- Important symbols: `poll_ms`.
- Integration role: backward-compatibility data source; comments say `AndroidSystemPropertyConfig` should be preferred instead.
- Risks: polling too frequently is discouraged (`> 100ms` required) and this path is already marked as legacy.
