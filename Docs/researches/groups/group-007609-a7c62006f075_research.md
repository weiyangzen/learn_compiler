## `sources/perfetto/ui/src/widgets/tree.ts`
Purpose: Mithril tree widgets for aligned left/right hierarchical rows, plus lazy child loading; important symbols are `Tree`, `TreeNode`, `LazyTreeNode`, `TreeAttrs`, `TreeNodeAttrs`, `LazyTreeNodeAttrs`, and helpers `getClassNameForNode`, `renderRight`, `isCollapsed`. Dependencies: Mithril, `classNames`, `hasChildren`, and `tree.scss`; integration role is reusable UI infrastructure for expandable stats/details panes. Risks/study notes: `icon` is declared but never rendered, leaf gutters still toggle collapse state, `LazyTreeNode` has no fetch error/cancellation handling and relies on redraw behavior after async completion rather than calling `m.redraw()` explicitly.

## `sources/perfetto/ui/src/widgets/virtual_overlay_canvas.scss`
Purpose: SCSS for overlay-canvas layout; key selectors are `.pf-virtual-overlay-canvas__content` and `__canvas-container`. Dependencies: consumed by the TS component via side-effect import; integration role is to make the content container positioning context and the overlay canvas absolute/fill-size with `pointer-events: none`. Risks/study notes: CSS is intentionally minimal, so stacking/z-index concerns are delegated to DOM order and parent styles.

## `sources/perfetto/ui/src/widgets/virtual_overlay_canvas.ts`
Purpose: Mithril component that hosts scrollable DOM content plus a viewport-sized floating canvas for large visualizations; important symbols are `VirtualOverlayCanvas`, `VirtualOverlayCanvasApi`, `VirtualOverlayCanvasDrawContext`, `VirtualOverlayCanvasAttrs`, `getScrollAxesFromOverflow`, and constants `CANVAS_OVERDRAW_PX`/`CANVAS_TOLERANCE_PX`. Dependencies: Mithril, `DisposableStack`, DOM helpers, geometry types, `VirtualCanvas`, `WebGLRenderer`, `Canvas2DRenderer`, and `Renderer`; integration role is bridging DOM layout/scrolling to a 2D or WebGL-backed drawing callback. Risks/study notes: redraw uses `assertExists` and will throw on stale API use, Canvas2D fallback allocates a fresh renderer per redraw, WebGL setup has no context-loss handling, and the code uses `using` transform scopes so toolchain support for explicit resource management matters.

## `sources/perfetto/ui/src/widgets/virtual_scroll_helper.ts`
Purpose: scroll/resize helper that maintains overdraw “zones” for virtualized content and optionally predicts motion from scroll velocity; important symbols are `VirtualScrollHelper`, `VirtualScrollHelperZoneConfig`, `calculatePredictiveOffset`, `recalculatePuckRect`, and `getTargetPuckRect`. Dependencies: `DisposableStack`, `Rect2D`, `Vector2D`, browser `ResizeObserver`, and scroll events; integration role is driving rectangle updates for components like `VirtualCanvas`. Risks/study notes: velocity compensation is only applied on the Y axis in the constructor path, thresholds/smoothing are hard-coded heuristics, and repeated callback-triggered relayout could cause churn if zone callbacks are expensive.

## `sources/perfetto/ui/tsconfig.base.json`
Purpose: shared TypeScript compiler baseline for the UI; important configuration is `target: es2022`, `module: esnext`, `moduleResolution: bundler`, `strict: true`, `allowJs: true`, source maps enabled, and numerous no-implicit/no-unused checks. Dependencies: extended by `tsconfig.json`; integration role is enforcing strict typing and modern module semantics across the UI build. Risks/study notes: `useUnknownInCatchVariables` is deliberately disabled, so exception paths remain loosely typed.

## `sources/perfetto/ui/tsconfig.json`
Purpose: concrete UI TS project config layered on the base config; important settings are `include: src/**/*`, exclusions for generated/service-worker/test output paths, `outDir`, DOM/ES2022 libs, path fallback for `@tsundoku/micromodal_types`, and `esModuleInterop`/`allowSyntheticDefaultImports`. Dependencies: extends `tsconfig.base.json`; integration role is the local compile graph for the UI source tree. Risks/study notes: excluded generated directories imply other tooling owns those artifacts, and the wildcard `paths` rule is broad enough that resolution behavior is worth checking when debugging imports.

## `sources/perfetto/ui/vite.config.mjs`
Purpose: Vite-based bundler/transpiler replacement for the older `tsc + rollup` path, with multiple custom plugins and one-bundle-per-process build selection; important symbols/config are `BUNDLE_CONFIGS`, env flags (`NO_SOURCE_MAPS`, `NO_TREESHAKE`, `MINIFY_JS`, `ENABLE_BIGTRACE`, `ENABLE_OPEN_PERFETTO_TRACE`, `IS_MEMORY64_ONLY`), and plugins `pluginEmbedMinimalSourceMap`, `pluginAllPluginsBarrel`, `pluginGenRelativeImports`, `pluginGenWasmGlueEsm`, plus `lezer()`. Dependencies: Vite, Node `fs/path/url`, `source-map`, `@lezer/generator/rollup`, generated `ui/src/gen`, and build.mjs conventions; integration role is producing IIFE bundles/CSS with symlink-aware import rewriting and runtime-embedded minimal sourcemaps. Risks/study notes: build hard-fails without `BUNDLE`, several behaviors depend on symlink canonicalization, source-map minimization rewrites paths heuristically, and CommonJS/UMD handling around generated wasm glue is fragile by design.

## `sources/perfetto/ui/vitest.config.mjs`
Purpose: standalone Vitest config decoupled from the bundle-oriented Vite config; important settings are `root: __dirname`, `lezer()` plugin, `process.env.NODE_ENV = "test"`, `environment: "happy-dom"`, and include globs for `_unittest.ts` and `_jsdomtest.ts`. Dependencies: Vitest config API and Lezer grammar compilation; integration role is stable test discovery even when invoked from build output directories. Risks/study notes: it intentionally does not inherit the full Vite plugin/resolution stack, so test/runtime differences versus production bundling can surface.

## `sources/pkg-config/Makefile.am`
Purpose: top-level automake file for building/installing `pkg-config`; important symbols are conditional `GLIB_SUBDIR`, `SUBDIRS`, Windows-specific `AM_CPPFLAGS` path escaping, `bin_PROGRAMS = pkg-config`, `HOST_TOOL` install hooks, and `DISTCHECK_CONFIGURE_FLAGS = --with-internal-glib`. Dependencies: automake conditionals from `configure.ac`, `Makefile.sources`, and optional internal `glib`; integration role is wiring compilation, docs/manpage distribution, gcov, and host-prefixed tool installation. Risks/study notes: distribution is intentionally coupled to internal glib, and the host-tool hooks manipulate installed symlinks directly.

## `sources/pkg-config/autogen.sh`
Purpose: bootstrap helper that runs `autoreconf -iv` and optionally `./configure`; important symbols are `PROJECT`, `srcdir`, `ORIGDIR`, and `NOCONFIGURE`. Dependencies: Autotools toolchain and generated `configure`; integration role is developer setup for source checkouts. Risks/study notes: shell quoting is minimal and assumes straightforward paths/tool availability.

## `sources/pkg-config/check/Makefile.am`
Purpose: declares the pkg-config test suite shell scripts and all distributed fixture `.pc` files; important symbols are `TESTS_ENVIRONMENT`, large `TESTS` list, and `EXTRA_DIST` enumerating fixture data trees. Dependencies: built `pkg-config`, selected POSIX shell, and all listed `.pc` fixtures; integration role is making tests hermetic and packaging all metadata files used by the shell checks. Risks/study notes: this file is the manifest for fixture coverage, so missing entries here silently remove cases from `dist` or `make check`.

## `sources/pkg-config/check/circular-1.pc`
Purpose: fixture for circular `Requires` handling; important fields are `Requires: circular-2`, `Libs: -lcirc1`, and `Cflags` under a distinct include path. Dependencies: `circular-2.pc`; integration role is one node in a 3-cycle consumed by `check-circular-requires`. Risks/study notes: verifies the resolver does not recurse forever and preserves per-node flags.

## `sources/pkg-config/check/circular-2.pc`
Purpose: second circular dependency fixture; important fields are `Requires: circular-3`, `Libs: -lcirc2`, and its own include directory. Dependencies: `circular-3.pc`; integration role is the middle edge of the 3-cycle. Risks/study notes: useful for studying how cycle detection reports intermediate nodes, not just endpoints.

## `sources/pkg-config/check/circular-3.pc`
Purpose: third circular dependency fixture closing the loop; important fields are `Requires: circular-1`, `Libs: -lcirc3`, and its unique include directory. Dependencies: `circular-1.pc`; integration role is the cycle terminator. Risks/study notes: this file makes the graph strongly cyclic rather than just mutually recursive pairs.

## `sources/pkg-config/check/config.sh.in`
Purpose: configure-substituted shell fragment exporting build/test paths and behavior knobs for shell tests; important symbols include source/build directory vars, `pc_path`, `system_include_path`, `system_library_path`, `list_indirect_deps`, `native_win32`, and `WINE`. Dependencies: `configure.ac` substitutions and shell test scripts that source it; integration role is test-time configuration plumbing. Risks/study notes: values are injected verbatim into shell syntax, so quoting correctness at configure time matters.

## `sources/pkg-config/check/conflicts-test.pc`
Purpose: fixture for `Conflicts` parsing and resolution; important fields are `Requires: public-dep` and `Conflicts: simple`. Dependencies: `public-dep.pc` and `simple.pc`; integration role is validating negative dependency compatibility rules. Risks/study notes: blank trailing lines are harmless but useful when checking parser tolerance.

## `sources/pkg-config/check/dependencies/a_dep_c.pc`
Purpose: dependency-order fixture where `a_dep_c` depends on `c_dep`; important fields are `Libs: -la_dep_c` and `Requires: c_dep`. Dependencies: `c_dep.pc`; integration role is one simple branch in the dependency ordering tests. Risks/study notes: shares the same prefix/lib/include paths as sibling fixtures so only graph shape differs.

## `sources/pkg-config/check/dependencies/b_dep_c.pc`
Purpose: sibling dependency-order fixture where `b_dep_c` also depends on `c_dep`; important fields mirror `a_dep_c` except `Libs: -lb_dep_c`. Dependencies: `c_dep.pc`; integration role is checking stable ordering/dedup when multiple parents share a child. Risks/study notes: useful for comparing sibling ordering behavior.

## `sources/pkg-config/check/dependencies/c_dep.pc`
Purpose: leaf dependency fixture with no further requirements; important fields are `Libs: -lc_dep` and absence of `Requires`. Dependencies: none beyond parser defaults; integration role is the common leaf for `a_dep_c` and `b_dep_c`. Risks/study notes: serves as the deduplication target in multiple graphs.

## `sources/pkg-config/check/dependencies/d_dep_e_f.pc`
Purpose: ordering fixture where one node requires `e_dep_g_f` then `f_dep_g`; important fields are `Libs: -ld_dep_e_f` and ordered `Requires`. Dependencies: `e_dep_g_f.pc`, `f_dep_g.pc`; integration role is testing whether repeated transitive `g_dep` is emitted once and in a consistent order. Risks/study notes: compare directly against `d_dep_f_e.pc` to study ordering sensitivity.

## `sources/pkg-config/check/dependencies/d_dep_f_e.pc`
Purpose: variant of the previous fixture with reversed direct dependency order; important fields are `Requires: f_dep_g e_dep_g_f`. Dependencies: `f_dep_g.pc`, `e_dep_g_f.pc`; integration role is isolating how user-declared order affects traversal/output. Risks/study notes: valuable for distinguishing stable-topological order from declaration order.

## `sources/pkg-config/check/dependencies/e_dep_g_f.pc`
Purpose: intermediate dependency fixture with overlapping transitive deps; important fields are `Libs: -le_dep_g_f` and `Requires: f_dep_g g_dep`. Dependencies: `f_dep_g.pc`, `g_dep.pc`; integration role is building a graph with both direct and indirect references to `g_dep`. Risks/study notes: designed to expose duplicate suppression logic.

## `sources/pkg-config/check/dependencies/f_dep_g.pc`
Purpose: intermediate dependency fixture depending only on `g_dep`; important fields are `Libs: -lf_dep_g`, `Requires: g_dep`. Dependencies: `g_dep.pc`; integration role is shared transitive node parent. Risks/study notes: small but central to dedup/order tests.

## `sources/pkg-config/check/dependencies/g_dep.pc`
Purpose: terminal dependency fixture with explicit empty `Requires:`; important fields are `Libs: -lg_dep`. Dependencies: none; integration role is the common sink for multiple graphs. Risks/study notes: empty `Requires:` checks that blank dependency fields parse cleanly.

## `sources/pkg-config/check/dependencies/h_dep_k_i_j.pc`
Purpose: larger dependency-order fixture with direct requirements `k_dep i_dep_k_j j_dep_k`; important fields are `Libs: -lh_dep_k_i_j` and multi-edge `Requires`. Dependencies: `k_dep.pc`, `i_dep_k_j.pc`, `j_dep_k.pc`; integration role is testing repeated direct/transitive appearance of `k_dep` and `j_dep_k`. Risks/study notes: good case for studying deterministic flattening.

## `sources/pkg-config/check/dependencies/i_dep_k_j.pc`
Purpose: intermediate fixture requiring `k_dep` and `j_dep_k`; important fields are `Libs: -li_dep_k_j`. Dependencies: `k_dep.pc`, `j_dep_k.pc`; integration role is one branch under `h_dep_k_i_j`. Risks/study notes: creates transitive duplication of `k_dep`.

## `sources/pkg-config/check/dependencies/j_dep_k.pc`
Purpose: simple dependency fixture requiring `k_dep`; important fields are `Libs: -lj_dep_k`, `Requires: k_dep`. Dependencies: `k_dep.pc`; integration role is shared subdependency in the `h/i/j/k` graph. Risks/study notes: leaf-parent pair used to check repeat elimination.

## `sources/pkg-config/check/dependencies/k_dep.pc`
Purpose: final leaf dependency fixture in the `h/i/j/k` set; important fields are `Libs: -lk_dep` and empty `Requires:`. Dependencies: none; integration role is the repeated terminal library. Risks/study notes: blank `Requires:` again stresses parser normalization.

## `sources/pkg-config/check/fields-blank.pc`
Purpose: parser fixture with blank `Requires`, `Libs`, and `Cflags`; important fields are intentionally empty payloads after the keys. Dependencies: none; integration role is validating that blank metadata fields are accepted. Risks/study notes: distinguishes empty-field handling from missing-field handling.

## `sources/pkg-config/check/flag-dup-1.pc`
Purpose: duplicate-flag stripping fixture with a mix of `-L`, `-l`, linker-group, and `-Xlinker` forms; important fields are `Libs` including `-Wl,--whole-archive ... -Xlinker -R`, plus `Cflags: -I... -DPATH1 -DFOO`. Dependencies: none; integration role is the base input for duplicate-collapse tests. Risks/study notes: `--Wl,--no-whole-archive` looks intentionally odd and is useful for parser/token-boundary tests.

## `sources/pkg-config/check/flag-dup-2.pc`
Purpose: second duplicate-flag stripping fixture layered on `flag-dup-1`; important fields mirror the first but add `Requires: flag-dup-1`. Dependencies: `flag-dup-1.pc`; integration role is checking cross-package dedup for both linker and compiler flags, especially repeated `-DFOO` and library-path tokens. Risks/study notes: validates behavior when duplicates are semantically significant but textually repeated.

## `sources/pkg-config/check/gtk/atk.pc`
Purpose: realistic GTK fixture for ATK metadata; important fields are `Requires: gobject-2.0`, `Libs: -latk-1.0`, and `Cflags` under `/atk-1.0`. Dependencies: `gobject-2.0.pc`; integration role is one node in the larger GTK dependency graph used by `check-gtk`. Risks/study notes: models public dependency propagation via `Requires`.

## `sources/pkg-config/check/gtk/cairo-gobject.pc`
Purpose: realistic GTK fixture for cairo’s gobject integration; important fields are `Requires: cairo gobject-2.0 glib-2.0`, `Libs: -lcairo-gobject`, and cairo include flags. Dependencies: `cairo.pc`, `gobject-2.0.pc`, `glib-2.0.pc`; integration role is a mid-level package in GTK stack resolution. Risks/study notes: whitespace around fields checks parser robustness.

## `sources/pkg-config/check/gtk/cairo.pc`
Purpose: fixture for cairo with substantial private deps; important fields are long `Requires.private` list, `Libs: -lcairo`, and duplicated `Libs.private: -lz -lz`. Dependencies: multiple GTK/X11/font packages; integration role is testing `Requires.private` and duplicate private libs. Risks/study notes: useful for static-vs-shared behavior and duplicate suppression.

## `sources/pkg-config/check/gtk/fontconfig.pc`
Purpose: realistic fontconfig metadata fixture; important fields are `Libs: -lfontconfig`, `Libs.private: -lexpat -lfreetype`, and generic include dir. Dependencies: private linkage only; integration role is one of cairo/pango transitive dependencies. Risks/study notes: private libs are the interesting part here, not `Requires`.

## `sources/pkg-config/check/gtk/freetype2.pc`
Purpose: freetype fixture with explicit empty `Requires` and `Libs.private`; important fields are `Libs: -lfreetype` and dual include dirs. Dependencies: none; integration role is a common leaf in the GTK graph. Risks/study notes: empty private fields ensure they do not emit noise.

## `sources/pkg-config/check/gtk/gdk-3.0.pc`
Purpose: GDK fixture representing a higher-level GTK component; important fields are `targets=x11`, `Requires: pango pangocairo gdk-pixbuf-2.0 cairo-gobject`, and `Libs: -lgdk-3`. Dependencies: multiple GTK text/rendering packages; integration role is one direct dependency of `gtk+-3.0`. Risks/study notes: `targets=x11` is metadata-only here but may matter for variable/field printing tests.

## `sources/pkg-config/check/gtk/gdk-pixbuf-2.0.pc`
Purpose: GdkPixbuf fixture with runtime loader variables and mixed public/private deps; important fields are `gdk_pixbuf_*` variables, `Requires: gobject-2.0`, `Requires.private: gmodule-no-export-2.0 libpng12`, `Libs.private: -lm`. Dependencies: `gobject-2.0.pc`, `gmodule-no-export-2.0.pc`, `libpng12.pc`; integration role is testing variable export and private dependency handling. Risks/study notes: extra blank lines help test parser tolerance.

## `sources/pkg-config/check/gtk/gio-2.0.pc`
Purpose: GIO fixture with tool-path variables and comma-separated `Requires`; important fields are `giomoduledir`, `glib_compile_schemas`, `Requires: glib-2.0,gobject-2.0,gmodule-no-export-2.0`, and `Libs.private: -lz -lresolv`. Dependencies: core GLib packages; integration role is a high-level GTK dependency exercising comma-separated package syntax. Risks/study notes: empty `Cflags:` is intentional.

## `sources/pkg-config/check/gtk/glib-2.0.pc`
Purpose: core GLib fixture; important fields are helper-tool variables (`glib_genmarshal`, `gobject_query`, `glib_mkenums`), `Libs: -lglib-2.0`, `Libs.private: -lrt`, and split include dirs. Dependencies: none; integration role is foundational package metadata for most GTK fixtures. Risks/study notes: variable printing is as important as dependency resolution here.

## `sources/pkg-config/check/gtk/gmodule-no-export-2.0.pc`
Purpose: GModule fixture for non-export variant; important fields are `gmodule_supported=true`, `Requires: glib-2.0`, `Libs: -lgmodule-2.0 -pthread -lrt`, `Libs.private: -ldl`, `Cflags: -pthread`. Dependencies: `glib-2.0.pc`; integration role is testing thread flags and private `dl` linkage. Risks/study notes: mixes compile and link pthread flags explicitly.

## `sources/pkg-config/check/gtk/gobject-2.0.pc`
Purpose: GObject fixture; important fields are `Requires: glib-2.0,gthread-2.0`, `Libs: -lgobject-2.0`, and `Libs.private: -lffi`. Dependencies: `glib-2.0.pc`, `gthread-2.0.pc`; integration role is a central GTK dependency. Risks/study notes: historical gthread dependency behavior is relevant in downstream tests.

## `sources/pkg-config/check/gtk/gthread-2.0.pc`
Purpose: GThread fixture with pthread flags; important fields are `Requires: glib-2.0`, `Libs: -lgthread-2.0 -pthread -lrt`, and `Cflags: -pthread`. Dependencies: `glib-2.0.pc`; integration role is thread-specific metadata for GTK resolution. Risks/study notes: demonstrates compile/link flag propagation from dependencies.

## `sources/pkg-config/check/gtk/gtk+-3.0.pc`
Purpose: top-level GTK+ fixture; important fields are `gtk_binary_version`, `gtk_host`, `Requires` on GDK/ATK/cairo/gio/pangoft2, `Libs: -lgtk-3`, and `Cflags` with `-DGSEAL_ENABLE`. Dependencies: most GTK graph nodes; integration role is the main integration test target for complex resolution. Risks/study notes: good summary fixture for observing flattened `--cflags`/`--libs` output.

## `sources/pkg-config/check/gtk/kbproto.pc`
Purpose: X keyboard protocol header fixture; important fields are only `Cflags: -I${includedir}` and version metadata. Dependencies: none; integration role is a lightweight X11 leaf. Risks/study notes: tests packages that contribute only compiler flags.

## `sources/pkg-config/check/gtk/libpng.pc`
Purpose: libpng fixture; important fields are `Libs: -lpng12`, `Libs.private: -lz -lm`, and include dir. Dependencies: none; integration role is private dependency of image/rendering stack. Risks/study notes: library name intentionally differs from package name.

## `sources/pkg-config/check/gtk/libpng12.pc`
Purpose: alternate package-name variant of the same libpng metadata; important fields match `libpng.pc` but package file name differs. Dependencies: none; integration role is specifically referenced by `gdk-pixbuf-2.0`. Risks/study notes: useful for package-name alias behavior.

## `sources/pkg-config/check/gtk/pango.pc`
Purpose: Pango fixture with module-version variable; important fields are `pango_module_version`, `Requires: glib-2.0,gobject-2.0,gmodule-no-export-2.0`, and `Libs: -lpango-1.0`. Dependencies: core GLib/GModule packages; integration role is text stack base package. Risks/study notes: another comma-separated `Requires` case.

## `sources/pkg-config/check/gtk/pangocairo.pc`
Purpose: Pangocairo bridge fixture; important fields are `Requires: pango cairo`, `Libs: -lpangocairo-1.0`, and pango include flags. Dependencies: `pango.pc`, `cairo.pc`; integration role is combined text/rendering dependency. Risks/study notes: straightforward public dependency aggregation case.

## `sources/pkg-config/check/gtk/pangoft2.pc`
Purpose: Pango FT2/fontconfig fixture; important fields are `Requires: pango freetype2 fontconfig` and `Libs: -lpangoft2-1.0`. Dependencies: `pango.pc`, `freetype2.pc`, `fontconfig.pc`; integration role is top-level GTK dependency for font handling. Risks/study notes: public dependency chain spans multiple leaf packages.

## `sources/pkg-config/check/gtk/pixman-1.pc`
Purpose: pixman fixture; important fields are `Cflags: -I.../pixman-1` and `Libs: -lpixman-1`. Dependencies: none; integration role is private cairo dependency. Risks/study notes: minimal leaf package.

## `sources/pkg-config/check/gtk/renderproto.pc`
Purpose: X render protocol header fixture; important fields are just versioned `Cflags`. Dependencies: none; integration role is header-only X11 dependency. Risks/study notes: no `Libs` field exercises partial metadata packages.

## `sources/pkg-config/check/gtk/x11.pc`
Purpose: X11 fixture with public and private requirements; important fields are variable `xthreadlib`, `Requires: xproto kbproto`, `Requires.private: xcb >= 1.1.92`, `Libs: -lX11`, `Libs.private: -lpthread`. Dependencies: `xproto.pc`, `kbproto.pc`, `xcb.pc`; integration role is a major transitive dependency for cairo/xrender. Risks/study notes: combines version constraints, private deps, and private libs.

## `sources/pkg-config/check/gtk/xau.pc`
Purpose: Xau fixture; important fields are `Requires: xproto`, `Libs: -lXau`, and include path. Dependencies: `xproto.pc`; integration role is private transitive dependency of `xcb`. Risks/study notes: small package that tests nested private dependency resolution.

## `sources/pkg-config/check/gtk/xcb.pc`
Purpose: XCB fixture; important fields are `xcbproto_version`, `Requires.private: xau >= 0.99.2`, `Libs: -lxcb`, and empty `Libs.private:`. Dependencies: `xau.pc`; integration role is a private X11 dependency. Risks/study notes: explicit empty private libs field should not add tokens.

## `sources/pkg-config/check/gtk/xproto.pc`
Purpose: Xproto header fixture; important fields are `includex11dir` variable and `Cflags: -I${includedir}`. Dependencies: none; integration role is foundational header-only dependency for several X packages. Risks/study notes: variable existence matters for print-variable tests.

## `sources/pkg-config/check/gtk/xrender.pc`
Purpose: Xrender fixture; important fields are `Requires: xproto renderproto >= 0.9 x11`, `Requires.private: x11`, `Libs: -lXrender`. Dependencies: `xproto.pc`, `renderproto.pc`, `x11.pc`; integration role is cairo private dependency. Risks/study notes: same package appears in public and private requirements, which is useful for dedup logic.

## `sources/pkg-config/check/includedir.pc`
Purpose: simple fixture for include-directory emission; important fields are nonstandard `includedir=${prefix}/include/somedir`, `Libs.private: -lm`, and `Cflags: -I${includedir}`. Dependencies: none; integration role is targeted by tests checking include-path handling. Risks/study notes: helps distinguish variable expansion from literal path printing.

## `sources/pkg-config/check/inst-uninstalled.pc`
Purpose: “uninstalled” variant fixture; important fields are `prefix=${pc_top_builddir}`, `Version: 2.0.0`, and local build-tree `Libs`/`Cflags`. Dependencies: runtime-provided `pc_top_builddir` variable; integration role is testing `-uninstalled` selection preference over installed packages. Risks/study notes: version intentionally exceeds `inst.pc`.

## `sources/pkg-config/check/inst.pc`
Purpose: installed counterpart to `inst-uninstalled.pc`; important fields are fixed `/inst` prefix and `Version: 1.0.0`. Dependencies: none; integration role is the fallback candidate when uninstalled lookup is disabled/unavailable. Risks/study notes: pair demonstrates version-independent preference for `-uninstalled`.

## `sources/pkg-config/check/missing-requires-private.pc`
Purpose: missing-private-dependency fixture; important fields are `Requires.private: pkg-non-existent-private-dep`, explicit `Libs`/`Cflags`, and extra variable `foodir: bar`. Dependencies: intentionally absent package; integration role is testing that private missing deps are handled differently from public ones. Risks/study notes: custom variable ensures parser continues after the missing reference.

## `sources/pkg-config/check/missing-requires.pc`
Purpose: missing-public-dependency fixture; important fields are `Requires: pkg-non-existent-dep`, `Libs`/`Cflags`, and `foodir: bar`. Dependencies: intentionally absent package; integration role is validating failure/warning behavior for unresolved public requirements. Risks/study notes: contrasts directly with `missing-requires-private.pc`.

## `sources/pkg-config/check/no-variables.pc`
Purpose: fixture with no variable assignments at all; important fields are only `Name`, `Description`, and `Version`. Dependencies: none; integration role is used by `--print-variables` tests to ensure empty variable sets are handled gracefully. Risks/study notes: good baseline for metadata-only packages.

## `sources/pkg-config/check/non-l-required.pc`
Purpose: fixture for ordering of non-`-l` library flags and cflags; important fields are `Libs: /non-l-required.a -pthread` and `Cflags: -I/non-l-required/include`. Dependencies: none; integration role is a required package for `non-l.pc`. Risks/study notes: absolute archive path and `-pthread` probe tokenization/order rules.

## `sources/pkg-config/check/non-l.pc`
Purpose: parent fixture for non-`-l` ordering tests; important fields are `Requires: non-l-required`, `Libs: /non-l.a`, and include flags. Dependencies: `non-l-required.pc`; integration role is checking how raw archive paths interleave with transitive flags. Risks/study notes: absolute libs bypass normal `-l` sorting logic.

## `sources/pkg-config/check/other.pc`
Purpose: alternate-flag fixture for `--cflags`/`--libs` variants; important fields are `Libs: -Wl,--as-needed -lother` and `Cflags: -DOTHER`. Dependencies: none; integration role is a secondary package used alongside others in command option tests. Risks/study notes: `-Wl,--as-needed` tests non-library linker flag preservation.

## `sources/pkg-config/check/pcfiledir.pc`
Purpose: relocation fixture based on `${pcfiledir}` magic variable; important fields are `prefix=${pcfiledir}` and derived `libdir`/`includedir`. Dependencies: parser/runtime support for `pcfiledir`; integration role is testing file-location-based relocation semantics. Risks/study notes: one of the key ABI-relevant relocation behaviors in pkg-config.

## `sources/pkg-config/check/pkgconfig/empty-prefix.pc`
Purpose: prefix-redefinition edge case with an explicitly empty `prefix`; important fields are `prefix=` and hardcoded `libdir`/`includedir`. Dependencies: none; integration role is testing whether magic prefix logic respects empty prefixes. Risks/study notes: separates “undefined” from “empty string” cases.

## `sources/pkg-config/check/pkgconfig/prefixdef-expanded.pc`
Purpose: relocation fixture with already-expanded path fields; important fields are literal `/reloc/lib` and `/reloc/include` instead of `${prefix}` references. Dependencies: none; integration role is testing prefix override when variables are expanded before use. Risks/study notes: contrasts with `prefixdef.pc` to verify rewrite heuristics.

## `sources/pkg-config/check/pkgconfig/prefixdef.pc`
Purpose: relocation fixture using `${prefix}`-derived paths; important fields are `prefix=/reloc`, `exec_prefix=${prefix}`, `libdir`, `includedir`. Dependencies: none; integration role is the canonical test for runtime prefix redefinition. Risks/study notes: compare with the expanded variant to see where rewrite stops working.

## `sources/pkg-config/check/private-dep.pc`
Purpose: private dependency target fixture; important fields are `Libs: -lprivate-dep` and private include path. Dependencies: none; integration role is the package referenced via `Requires.private` from `requires-test.pc` and version tests. Risks/study notes: minimal by design so only dependency mode matters.

## `sources/pkg-config/check/public-dep.pc`
Purpose: public dependency target fixture; important fields are `Requires.private:` empty, `Libs: -lpublic-dep`, and include path. Dependencies: none; integration role is the package referenced via `Requires` from several fixtures. Risks/study notes: explicit empty `Requires.private` helps test normalization.

## `sources/pkg-config/check/requires-test.pc`
Purpose: mixed public/private dependency fixture; important fields are `Requires: public-dep >= 1`, `Requires.private: private-dep >= 1`, and local `Libs`/`Cflags`. Dependencies: `public-dep.pc`, `private-dep.pc`; integration role is a core test for static/private dependency behavior. Risks/study notes: versioned constraints exercise comparator parsing.

## `sources/pkg-config/check/requires-version-1.pc`
Purpose: version-comparison fixture using `!=`; important fields are `Requires: public-dep != 1.0.0`. Dependencies: `public-dep.pc`; integration role is testing non-equality comparator semantics. Risks/study notes: no `Libs`/`Cflags` keeps the case focused on comparison logic.

## `sources/pkg-config/check/requires-version-2.pc`
Purpose: version-comparison fixture mixing `>=`, `>`, and private `=` constraints; important fields are `Requires: public-dep >= 1 simple > 0` and `Requires.private: private-dep = 1.0.0`. Dependencies: `public-dep.pc`, `simple.pc`, `private-dep.pc`; integration role is a multi-constraint parser/resolver test. Risks/study notes: checks tokenization across multiple package/version pairs on one line.

## `sources/pkg-config/check/requires-version-3.pc`
Purpose: version-comparison fixture mixing `<=`, `<`, and private `!=`; important fields are `Requires: public-dep <= 1.0.0 simple < 999` and `Requires.private: private-dep != 4.0`. Dependencies: `public-dep.pc`, `simple.pc`, `private-dep.pc`; integration role is the complement of the previous version test. Risks/study notes: useful for confirming each comparator branch, not just positive comparisons.

## `sources/pkg-config/check/simple.pc`
Purpose: baseline simple package fixture; important fields are empty `Requires`, `Libs: -lsimple`, `Libs.private: -lm`, and standard include dir. Dependencies: none; integration role is the control case used by many shell tests and by `conflicts-test.pc`. Risks/study notes: this is the reference “normal” package behavior.

## `sources/pkg-config/check/sort-order-1-1.pc`
Purpose: sort-order fixture with `-Wl,-O1` flags and no dependencies; important fields are `Libs: -L... -Wl,-O1 -lpath1` and `Cflags: -DPATH1`. Dependencies: none; integration role is one endpoint in a cyclic-looking but resolvable ordering test trio. Risks/study notes: compare with `sort-order-2-1` and `sort-order-3-1` for traversal order.

## `sources/pkg-config/check/sort-order-1-2.pc`
Purpose: second sort-order base fixture identical in flags to `1-1` but participating in a different graph. Dependencies: none; integration role is paired with `2-2` and `3-2` to test ordering under shared ancestors. Risks/study notes: same payload means only graph shape should change output.

## `sources/pkg-config/check/sort-order-1-3.pc`
Purpose: sort-order fixture that depends on `sort-order-2-3`; important fields are `Requires: sort-order-2-3` plus `-Wl,-O1`/`-DPATH1`. Dependencies: `sort/sort-order-2-3.pc`; integration role is top node of the `1-3 -> 2-3 -> 3-3` chain. Risks/study notes: tests multi-directory lookup and flag ordering.

## `sources/pkg-config/check/sort/sort-order-2-1.pc`
Purpose: sort-order fixture with `-Wl,-O2` depending on `sort-order-1-1`; important fields are `Requires: sort-order-1-1`. Dependencies: sibling-tree package in parent dir; integration role is middle node for the `1-1/2-1/3-1` scenario. Risks/study notes: directory nesting checks path search recursion.

## `sources/pkg-config/check/sort/sort-order-2-2.pc`
Purpose: sort-order fixture depending on `sort-order-1-2`; important fields mirror `2-1` but point to the `1-2` branch. Dependencies: `sort-order-1-2.pc`; integration role is intermediate node for the `3-2` graph. Risks/study notes: used to see whether depth-first traversal preserves parent order.

## `sources/pkg-config/check/sort/sort-order-2-3.pc`
Purpose: sort-order fixture depending on `sort-order-3-3`; important fields are `Requires: sort-order-3-3` and `-Wl,-O2`. Dependencies: nested `sort-order-3-3.pc`; integration role is middle node of the linear `1-3/2-3/3-3` chain. Risks/study notes: chain order should be especially easy to inspect.

## `sources/pkg-config/check/sort/sort/sort-order-3-1.pc`
Purpose: deepest sort-order fixture depending on `sort-order-2-1`; important fields are `-Wl,-O3`, `-DPATH3`, and `Requires: sort-order-2-1`. Dependencies: `sort-order-2-1.pc`; integration role is top/deep node for testing nested lookup and potential reorder. Risks/study notes: symmetric with `3-2`/`3-3` but with a simpler edge set.

## `sources/pkg-config/check/sort/sort/sort-order-3-2.pc`
Purpose: deepest sort-order fixture with two dependencies `sort-order-2-2 sort-order-1-2`; important fields expose repeated transitive access to `1-2`. Dependencies: `sort-order-2-2.pc`, `sort-order-1-2.pc`; integration role is the most interesting sort/dedup case in this family. Risks/study notes: directly probes whether direct requirements outrank already-reachable transitive ones.

## `sources/pkg-config/check/sort/sort/sort-order-3-3.pc`
Purpose: leaf sort-order fixture with no `Requires`; important fields are `-Wl,-O3` and `-DPATH3`. Dependencies: none; integration role is the terminal node in the `1-3/2-3/3-3` chain. Risks/study notes: acts as the final flag contributor only.

## `sources/pkg-config/check/special-flags.pc`
Purpose: parser/ordering fixture for unusual compiler/linker flags; important fields are `Libs` containing `-framework`, `-Wl,-framework`, and multiple `-L` paths, plus `Cflags` containing `-isystem`, `-idirafter`, `-g`, and generic custom flags. Dependencies: none; integration role is validating that pkg-config preserves flag classes and ordering beyond simple `-I/-L/-l`. Risks/study notes: especially relevant for macOS and compiler-driver-specific token handling.

## `sources/pkg-config/check/sub/broken.pc`
Purpose: malformed `.pc` fixture; important fields intentionally repeat `Name:` twice. Dependencies: none; integration role is used to ensure parser errors are detected for duplicate/invalid fields. Risks/study notes: tiny but high-signal negative test.

## `sources/pkg-config/check/sub/sub1.pc`
Purpose: subdirectory lookup fixture; important fields are `Libs: -lsub1` and `/sub/...` paths. Dependencies: none; integration role is confirming recursive directory search under `PKG_CONFIG_PATH`-like inputs. Risks/study notes: file location, not metadata complexity, is the main point.

## `sources/pkg-config/check/sub/sub2.pc`
Purpose: second subdirectory lookup fixture with different version and library name; important fields are `Version: 2.0.0`, `Libs: -lsub2`. Dependencies: none; integration role is a sibling path-search case. Risks/study notes: version difference can help distinguish which file was actually selected.

## `sources/pkg-config/check/system.pc`
Purpose: fixture for system include/library path filtering; important fields are `/usr`-derived `libdir`/`includedir`, `Libs: -L${libdir} -lsystem`, and `Cflags: -I${includedir}`. Dependencies: none; integration role is used with configured system path defaults to test elision of system `-I/-L` flags. Risks/study notes: behavior depends on values emitted by `configure.ac`.

## `sources/pkg-config/check/tilde.pc`
Purpose: fixture for literal `~` handling; important fields are `Libs: -L~` and `Cflags: -I~`. Dependencies: none; integration role is checking whether pkg-config expands or preserves tilde-like tokens. Risks/study notes: shell expansion must not happen during parsing itself.

## `sources/pkg-config/check/variables.pc`
Purpose: complex variable-expansion fixture; important fields are `cppflags` with line continuation and escaped quotes, and `Cflags: -I${includedir} ${cppflags}`. Dependencies: none; integration role is testing variable definition, multiline continuation, and expansion order. Risks/study notes: quoting/escape behavior is the core study point.

## `sources/pkg-config/check/whitespace.pc`
Purpose: whitespace and quoting fixture; important fields are paths with spaces in `libdir`/`includedir`, escaped and quoted tokens in `Libs`/`Cflags`, and a raw `-r:foo`. Dependencies: `$(top_builddir)` variable reference is intentionally shell-make-like text, not pkg-config syntax. Integration role: validates token splitting/escaping around spaces. Risks/study notes: one of the highest-value parser edge-case fixtures.

## `sources/pkg-config/config.h.win32.in`
Purpose: Windows-specific config header template for non-autoconf/MSVC-style builds; important macros include `ENABLE_DEFINE_PREFIX`, `ENABLE_INDIRECT_DEPS`, `HAVE_*` header availability guards keyed on `_MSC_VER`, package metadata defines, and inode/file-size portability flags. Dependencies: substituted by `configure` into `config.h.win32`; integration role is controlling Windows compilation behavior when Autotools-generated probing is unavailable. Risks/study notes: many platform capabilities are hardcoded by compiler version rather than probed.

## `sources/pkg-config/configure.ac`
Purpose: main Autoconf script for pkg-config; important configuration areas are default `.pc` search path calculation, system include/library path suppression, indirect-deps detection via libtool, Win32/prefix/host-tool toggles, internal vs external GLib selection, gcov support, and generated outputs (`Makefile`, `pkg.m4`, `check/config.sh`, `config.h.win32`). Dependencies: Autoconf/Automake/Libtool, `pkg.m4.in`, optional bundled `glib`, and shell tools; integration role is generating all make/config artifacts and ABI-affecting compile definitions. Risks/study notes: it contains many runtime probes and platform heuristics, so cross-compilation depends heavily on cache/config args.

## `sources/pkg-config/glib-patches/update-glib.sh`
Purpose: maintenance script for refreshing the bundled GLib snapshot from a local Git checkout; important symbols are `tag=2.38.2`, optional `--commit`, aggressive pruning of directories/files, and patch application from `glib-patches/patchlist`. Dependencies: `git`, `patch`, `tar`, local repo checkout, and patch files; integration role is vendor-update automation for the internal GLib copy. Risks/study notes: destructive `rm -rf glib` behavior is intentional, and the script assumes the upstream tree layout matches the pruning rules.

## `sources/pkg-config/glib/Makefile.am`
Purpose: top-level automake file for the bundled GLib subtree; important symbols are `SUBDIRS = . m4macros glib`, `AM_CPPFLAGS` with `-DGLIB_COMPILATION`, `DISTCHECK_CONFIGURE_FLAGS`, and helper targets `release`, `sanity`, `snapshot`, `dist-hook`. Dependencies: `glib.mk`, generated `README`, and subdir makefiles; integration role is packaging/build orchestration for the vendored GLib used by pkg-config. Risks/study notes: this is an imported upstream build system, so local modifications should be kept minimal and patch-driven.

## `sources/pkg-config/glib/README.in`
Purpose: upstream GLib release/readme template with installation, bug-reporting, and version-specific notes; important content includes GLib version substitution and long compatibility notes across releases. Dependencies: substituted to `README` during configure; integration role is distributed documentation, not executable build logic. Risks/study notes: historically useful for ABI/context, but not authoritative for current local patches.

## `sources/pkg-config/glib/acglib.m4`
Purpose: GLib-specific Autoconf macro library; important symbols include compatibility shims `GLIB_TR_SH`/`GLIB_TR_CPP`, helper macros like `GLIB_AC_DIVERT_BEFORE_HELP`, `GLIB_SIZEOF`, `GLIB_BYTE_CONTENTS`, `GLIB_CHECK_VALUE`, `GLIB_CHECK_COMPILE_WARNINGS`, and `GLIB_ASSERT_SET`. Dependencies: Autoconf m4 environment and consumers such as `glib/configure.ac`; integration role is providing reusable probe/build macros for the bundled GLib configure script. Risks/study notes: several macros rely on deprecated `AC_TRY_*` forms and runtime execution, which matters for modern toolchains/cross builds.

## `sources/pkg-config/glib/acinclude.m4`
Purpose: broader macro include file for GLib configure support; important symbols are probes like `AC_FUNC_VSNPRINTF_C99`, `AC_FUNC_SNPRINTF_C99`, `AC_FUNC_PRINTF_UNIX98`, XML catalog helpers, and portability/type macros (`bh_C_SIGNED`, `jm_AC_TYPE_LONG_LONG`, `gt_TYPE_LONGDOUBLE`, `jm_AC_TYPE_INTMAX_T`, etc.). Dependencies: Autoconf and included macro files (`acglib.m4`, libcharset/gettext macros); integration role is extending `glib/configure.ac` with many low-level feature tests. Risks/study notes: this is heavily legacy Autoconf code and directly influences ABI-sensitive typedef/format decisions.

## `sources/pkg-config/glib/configure.ac`
Purpose: full upstream-style GLib configure script for the vendored static build; important areas include version/libtool numbers, platform detection (Win32, BeOS, Carbon, Cocoa, Android, Linux), debug/memory/runtime options, iconv/gettext handling, threading model selection, atomic capability detection, module loader detection, many function/header/type probes, and generation of `glib/glibconfig.h`. Dependencies: macros from `acinclude.m4`, Libtool, compiler/linker/runtime probe execution, and subdir makefiles; integration role is producing the internal GLib build and its ABI/config headers for pkg-config. Risks/study notes: extremely probe-heavy and cross-compilation-sensitive, with outputs that directly determine type sizes, formats, visibility, threading, and atomic semantics.

## `sources/pkg-config/glib/glib.mk`
Purpose: shared make fragment for GLib testing/coverage/install-test conventions; important symbols are `GTESTER`, `GTESTER_REPORT`, `TEST_PROGS` assembly, recursive `test`/`test-report`/`perf-report` targets, lcov helpers, and installed/uninstalled test variable conventions. Dependencies: Automake variables, GLib test binaries, and environment variables like `GTESTER_LOGDIR`; integration role is standardizing how GLib subdirs declare and run tests. Risks/study notes: this file encodes nontrivial policy around what gets built, run, distributed, and installed as tests.

## `sources/pkg-config/glib/glib/Makefile.am`
Purpose: automake file for building `libglib-2.0.la` inside the vendored GLib; important symbols are generated `glibconfig-stamp`, optional `gnulib` printf fallback, large `libglib_2_0_la_SOURCES` list, platform-specific source additions, public/deprecated header lists, `glib-public-headers.txt`, Win32 resource/MSVC import-lib rules, and link flags using hidden visibility. Dependencies: `glib.mk`, outputs from `configure.ac`, libcharset/gnulib subdirs, thread/platform conditionals, and many C sources; integration role is the concrete build manifest for the bundled GLib library. Risks/study notes: source list and header exports are ABI-significant, and platform branches mean build behavior differs materially across OS/toolchains.

## `sources/pkg-config/glib/glib/deprecated/gallocator.c`
Purpose: deprecated allocator API compatibility layer implemented on top of `g_slice`; important symbols are `_GMemChunk { guint alloc_size; }`, `g_mem_chunk_*`, and no-op compatibility stubs for old allocator push/pop/info APIs. Dependencies: `gmessages.h` for runtime checks and `gslice.h` for actual allocation; integration role is preserving old GLib API/ABI without retaining original allocator internals. Risks/study notes: most functions are stubs or trivial wrappers, so legacy callers get compatibility but not old semantics like pooled allocation behavior.

## `sources/pkg-config/glib/glib/deprecated/gallocator.h`
Purpose: deprecated public declarations/macros for GLib allocator/mem-chunk APIs; important symbols are `GAllocator`, `GMemChunk`, legacy constants (`G_ALLOC_ONLY`, etc.), convenience macros (`g_chunk_new`, `g_mem_chunk_create`), and `GLIB_DEPRECATED` declarations. Dependencies: included only via `<glib.h>` or `GLIB_COMPILATION`; integration role is preserving source compatibility for removed allocation patterns. Risks/study notes: the header exposes APIs whose implementation is intentionally reduced to thin compatibility wrappers.

## `sources/pkg-config/glib/glib/deprecated/gcache.c`
Purpose: deprecated refcounted cache implementation built on `GHashTable`; important symbols are `_GCacheNode` with `value`/`ref_count`, `_GCache` with function pointers and `key_table`/`value_table`, and public functions `g_cache_new`, `g_cache_insert`, `g_cache_remove`, `g_cache_*_foreach`. Dependencies: `gslice`, `ghash`, and GLib test/runtime helpers for precondition checks; integration role is maintaining the old `GCache` API atop existing GLib primitives. Risks/study notes: ownership is manual and keyed by user callbacks, `g_cache_value_foreach` is deprecated because it exposes internal node associations, and there is no explicit locking despite the historical “MT safe” comment.

## `sources/pkg-config/glib/glib/deprecated/gcache.h`
Purpose: deprecated public interface for `GCache`; important symbols are opaque `GCache`, callback typedefs `GCacheNewFunc`/`GCacheDupFunc`/`GCacheDestroyFunc`, and the deprecated function declarations. Dependencies: `glist.h` for hash/equality callback types via broader GLib headers; integration role is source/API surface for the compatibility implementation in `gcache.c`. Risks/study notes: callback signatures are historically awkward (`GCacheDupFunc` takes `value` but actually duplicates a key), which is explicitly documented in the implementation comments.
