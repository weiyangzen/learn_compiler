## `sources/perfetto/src/trace_processor/util/proto_to_args_parser.cc`
- Purpose: reflective protozero decoder that flattens arbitrary protobuf messages into arg key/value emissions through `ProtoToArgsParser::Delegate`, with a specialized non-recursive path for Perfetto `DebugAnnotation`.
- Important symbols: `WorkItem`, `DebugAnnotationWorkItem`, and `NestedValueWorkItem` are the explicit stack frames; `RunWorkLoop` dispatches the iterative traversal; `ScopedNestedKeyContext` maintains/restores `key_prefix_`; `ParsePackedField`, `ParseSimpleField`, `AddDefault`, and `AddEnum` handle scalar encoding cases and descriptor-driven defaults.
- Dependencies: relies on `DescriptorPool`/`ProtoDescriptor`/`FieldDescriptor` reflection from `descriptors.h`, protozero decoders/field accessors/packed iterators, Perfetto status helpers, and interned-data/debug-annotation proto definitions.
- Integration role: core bridge from serialized protos to trace-processor arg tables or other delegate-backed sinks; field/type overrides let callers substitute custom expansion logic, and `EnableDebugAnnotationParsing` switches generic message parsing into the special annotation semantics when needed.
- Risks: parser state (`allowed_fields_`, `unknown_extensions_`, `add_defaults_`, `work_stack_`, scratch vectors) is per-call mutable and assumes single-threaded reuse; `ParsePackedField` ignores the `parse(...)` callback status, so override/simple-field failures inside packed fields appear silently dropped; default parsing uses `.value()` on string-to-number conversions and trusts descriptor contents; `DebugAnnotation` naming sanitizes `.[]` only, so other path-shaping characters are preserved.
- Study notes: the major design choice is explicit stack traversal to avoid C++ recursion for `DebugAnnotation -> proto_value -> DebugAnnotation` cycles and deep nesting; note the distinction between `flat_key` and `key` (`flat_key` drops array indices, `key` keeps them for display/storage semantics).

## `sources/perfetto/src/trace_processor/util/proto_to_args_parser.h`
- Purpose: public API and contracts for descriptor-driven proto-to-args parsing, override hooks, nested-key scoping, and specialized `DebugAnnotation` handling.
- Important symbols: `Key` stores `flat_key` plus indexed `key`; `Delegate` defines the sink interface plus interned-message lookup and array-index bookkeeping; `ScopedNestedKeyContext` is the RAII key-prefix mechanism; override types are `ParsingOverrideForField` and `ParsingOverrideForType`.
- Dependencies: depends on protozero field APIs, `DescriptorPool`, `InternedMessageView`, `PacketSequenceStateGeneration`, and Perfetto status/status-macro utilities.
- Integration role: consumers instantiate `ProtoToArgsParser` with a populated descriptor pool, implement `Delegate`, optionally install overrides, and call `ParseMessage` or `ParseDebugAnnotation`; private `WorkItemVariant` and scratch storage show this class owns the traversal engine rather than delegating to helper objects.
- Risks: header documents precedence/semantics carefully, but mutable parser members make reentrancy and concurrent use unsafe; `Type` overrides can mutate nested key state via `ScopedNestedKeyContext&`, so override authors can easily break naming invariants if careless.
- Study notes: the header comments explain the two override return conventions: `std::nullopt` means “did not fully handle, continue default parsing”, while a `base::Status` means “handled or failed, stop default parsing for that field/type”.

## `sources/perfetto/src/trace_processor/util/proto_to_args_parser_unittest.cc`
- Purpose: broad behavioral coverage for reflective proto parsing, overrides, defaults, packed-field tolerance, numeric width/sign correctness, and the dedicated `DebugAnnotation` traversal path.
- Important symbols: `ProtoToArgsParserTest` and `DebugAnnotationParserTest` are fake delegates that capture serialized `"flat key value"` strings; helper `ParseDebugAnnotation` drives the specialized entry point; tests around `GetArrayEntryIndex`/`IncrementArrayEntryIndex` validate cross-message array merging semantics.
- Dependencies: uses generated protozero test protos/descriptors, `InternedMessageView`, `PacketSequenceStateBuilder`, `TraceStorage`, and GTest/GMock matchers.
- Integration role: documents intended external behavior more clearly than the implementation in some areas, especially override precedence, how empty messages map to `[NULL]`, and how interned debug-annotation names/strings are resolved through delegate state.
- Risks surfaced by tests: error cleanup is important because parser work items store raw pointers/byte spans; dedicated regression tests verify stale work state is cleared after failed debug-annotation parsing. The tests do not appear to assert packed-field override error propagation, which is notable given the implementation.
- Study notes: good entry tests are `BasicSingleLayerProto`, `AddsDefaults`, `DeeplyNestedProtoValueCycle`, and `ErrorClearsPersistentWorkState`; they map directly to the implementation’s hardest branches.

## `sources/perfetto/src/trace_processor/util/protozero_to_json.cc`
- Purpose: descriptor-aware conversion from protozero bytes to JSON, including packed/unpacked repeated handling, enum stringification, unknown-field fallback, optional inline error reporting, and optional inline field-option annotations.
- Important symbols: `JsonBuilder` wraps `json::JsonSerializer` plus error accumulation; `InnerMessageField` is the core walker; `VarIntField`/`Fixed32Field`/`Fixed64Field`/`LengthField` implement wire-type decoding; `MessageFieldOptionsToJson` and `PopulateAllowedFieldOptionsSet` synthesize the `__annotations` tree.
- Dependencies: `DescriptorPool`, `FieldDescriptor`/`ProtoDescriptor`, protozero decoders and packed iterators, `json_serializer.h`, `descriptor.pbzero.h`, and base string joining.
- Integration role: utility for user-facing serialization/debugging paths where preserving as much information as possible is preferable to failing hard; repeated fields are emitted once as JSON arrays by rescanning the message and suppressing later duplicates via `fields_seen`.
- Risks: unknown/mismatched fields fall back to numeric field IDs and raw wire decoding, which is lossy for true schema mismatches; bytes are emitted as raw strings, not base64; repeated-field handling rescans the message for each repeated field, which is simple but potentially expensive on wide messages; error handling is additive and inline only when requested, not status-returning.
- Study notes: the code intentionally accepts packed payloads even if descriptors do not mark fields packed, mirroring protobuf wire compatibility. Extension fields can optionally use fully qualified names in output.

## `sources/perfetto/src/trace_processor/util/protozero_to_json.h`
- Purpose: small public surface for converting protozero messages into JSON with selectable formatting and metadata/error emission.
- Important symbols: `Flags` enum (`kPretty`, `kInlineErrors`, `kInlineAnnotations`) and two `ProtozeroToJson` overloads for `ConstBytes` versus `std::vector<uint8_t>`.
- Dependencies: only exposes `DescriptorPool` and `protozero::ConstBytes`; implementation details stay hidden.
- Integration role: convenience API for trace-processor code that already has a descriptor pool and wants schema-informed JSON without dealing with lower-level serializers.
- Risks: header comment says “text proto format string”, but the API is JSON; that comment drift could confuse readers.
- Study notes: flags are bitwise-combinable; the API always returns a string rather than a status/error object, so consumers must inspect inline error output if they care about malformed data.

## `sources/perfetto/src/trace_processor/util/protozero_to_json_unittests.cc`
- Purpose: exhaustive format-level validation of JSON output across scalar types, enums, unknown fields, repeated/packed encodings, nested messages, extra bytes, annotation emission, and descriptor-availability fallbacks.
- Important symbols: `ProtozeroToJsonTestMessageTest` centralizes test descriptor-pool setup from `kTestMessagesDescriptor`; standalone-build-only annotation coverage uses Chrome metric descriptors/options.
- Dependencies: generated protozero test messages, Perfetto track-event descriptors, JSON string utilities, and GTest/GMock.
- Integration role: serves as executable spec for how schema mismatches degrade: unknown enums become numbers, unknown field IDs become numeric JSON keys, non-existing top-level types still serialize raw fields, and packed decoding errors produce partial arrays plus `__error` when enabled.
- Risks surfaced by tests: output stability is strict string-based, so serializer whitespace/escaping changes are API-visible; there is no separate status channel, so correctness of inline error text matters for consumers and tests.
- Study notes: the tests make clear the asymmetry between JSON and text utilities: JSON groups repeated occurrences into arrays, while text prints repeated fields as multiple lines.

## `sources/perfetto/src/trace_processor/util/protozero_to_text.cc`
- Purpose: converts protozero bytes into protobuf text-format-like output, preserving unknown fields/comments about decoding issues and supporting either multiline or single-line formatting.
- Important symbols: `QuoteAndEscapeTextProtoString` mirrors Java protobuf escaping; `ProtozeroToTextInternal` is the recursive walker; `PrintVarIntField`, `PrintFixed32Field`, `PrintFixed64Field`, and `PrintLengthDelimitedField` map wire types to textual output; `PrintPackedField` expands packed repeated values into repeated field lines.
- Dependencies: descriptor reflection, protozero field/decoder utilities, base string helpers, and `descriptor.pbzero.h`.
- Integration role: diagnostic/debugging serializer closer to protobuf text format than JSON, including extension-name formatting (`[perfetto.protos.<name>]`) and explicit comments for unsupported packed types or trailing garbage.
- Risks: unlike `proto_to_args_parser`, this path is recursive and could grow C++ stack on deeply nested messages; packed `BOOL`, `SINT32`, and `SINT64` are explicitly unsupported and degrade to comments plus raw string output; output is best-effort, not strict protobuf `TextFormat`.
- Study notes: when `skip_unknown_fields` is true, unknown fields are elided entirely; otherwise unknown fixed-width fields are rendered as padded hex, which is useful for wire-debugging.

## `sources/perfetto/src/trace_processor/util/protozero_to_text.h`
- Purpose: public API for text-format-style protozero rendering.
- Important symbols: `NewLinesMode` toggles multiline versus space-separated output; `ProtozeroToText` overloads accept `ConstBytes` or `std::vector<uint8_t>`, with optional initial indent depth and unknown-field skipping.
- Dependencies: only exposes `DescriptorPool` and protozero byte view types.
- Integration role: lightweight wrapper for call sites that need human-readable proto inspection rather than structured JSON.
- Risks: overloads differ slightly in optional parameters (`initial_indent_depth` only on the `ConstBytes` overload), which can surprise callers if they switch representations.
- Study notes: default mode is multiline with unknown fields included.

## `sources/perfetto/src/trace_processor/util/protozero_to_text_unittests.cc`
- Purpose: validates text serialization across schema-aware values, unknown/mismatched fields, packed decoding, escaping, nested formatting, and extra-byte reporting.
- Important symbols: `ProtozeroToTextTestMessageTest` provides reusable descriptor setup; tests assert both exact full strings and prefix matches where floating-point formatting is platform-sensitive.
- Dependencies: same general test fixture pattern as the JSON tests, using generated example protos and GTest/GMock.
- Integration role: captures intended human-readable output conventions: repeated packed values become repeated lines, unknown fixed fields use zero-padded hex, extra trailing bytes are emitted as `# Extra bytes` comments, and unsupported packed types emit a comment before raw rendering.
- Risks surfaced by tests: output is intentionally not identical to `protoc --decode` on malformed inputs; comments in tests note that Perfetto chooses partial/best-effort output where protoc may fail hard.
- Study notes: compare these tests against the JSON suite to understand deliberate serializer differences rather than accidental inconsistencies.

## `sources/perfetto/src/trace_processor/util/simple_json_parser.cc`
- Purpose: tiny implementation file adding array-collection helpers on top of `SimpleJsonParser`.
- Important symbols: `CollectUint32Array`, `CollectInt64Array`, `CollectStringArray`, and `CollectDoubleArray` all delegate to `ForEachArrayElement` plus typed getters and silently skip elements of the wrong type.
- Dependencies: `StatusOr`, `RETURN_IF_ERROR`, and the parser interface from the header.
- Integration role: convenience layer for common “parse homogeneous JSON array into vector” cases without forcing repeated callback boilerplate at call sites.
- Risks: heterogeneous arrays do not fail; non-matching elements are ignored, which may hide malformed input if callers expect strict typing.
- Study notes: behavior here inherits all cursor movement semantics from `ForEachArrayElement`; the methods themselves do not perform extra structure validation beyond iteration success.

## `sources/perfetto/src/trace_processor/util/simple_json_parser.h`
- Purpose: higher-level wrapper around the lower-level JSON iterator that provides callback-based object/array traversal, typed accessors, skip support, and raw-scope capture.
- Important symbols: `FieldResult` communicates handled/skip/error outcomes from object-field callbacks; `Parse` initializes iterator state; `ForEachField` auto-skips nested unknown object fields when callback returns `Skip`; `ForEachArrayElement` leaves nested-scope consumption to the caller; `CollectRawObjectOrArray` returns raw bytes for the current nested value.
- Dependencies: `json_parser.h` iterator/value model, `base::Status`/`StatusOr`, status macros, and standard optional/variant/string-view types.
- Integration role: intended ergonomic facade for trace-processor code that parses small JSON fragments without directly manipulating the iterator parse stack.
- Risks: numeric getters accept both integer and double values via casts, so range/precision truncation is possible (`GetUint32` only checks non-negativity, not upper bound); arrays do not auto-skip unconsumed nested objects/arrays, so misuse can desynchronize traversal; parser copies the input JSON string internally, which is safe but adds allocation.
- Study notes: `SkipCurrentScope` is optimized for objects by using `ParseObjectFieldWithoutRecursing`, but arrays are skipped by recursive stepping; that difference matters if studying parse-stack behavior.

## `sources/perfetto/src/trace_processor/util/simple_json_parser_unittest.cc`
- Purpose: minimal functional coverage for nested traversal, skip behavior, and error propagation in `SimpleJsonParser`.
- Important symbols: `ArrayOfObjectsWithNestedArrays` exercises the intended “walk object -> array -> nested object -> nested array” style; `SkipDeeplyNested` validates `FieldResult::Skip` on deeply nested unknown objects; `ParseErrorDuringIteration` checks deferred parse failure reporting.
- Dependencies: only GTest/GMock and the parser header.
- Integration role: demonstrates expected consumer patterns directly in tests, especially composing `ForEachField` and `ForEachArrayElement` without manual iterator management.
- Risks: coverage is narrow relative to the API surface; there are no tests for `CollectUint32Array`, `CollectDoubleArray`, `CollectRawObjectOrArray`, numeric truncation cases, or array-scope misuse.
- Study notes: the tests imply the parser is designed for permissive extraction, not schema enforcement.

## `sources/perfetto/src/trace_processor/util/simple_json_serializer.cc`
- Purpose: callback-oriented facade over `JsonSerializer`, providing typed dict/array/value writers with nested lambdas instead of manual `OpenObject`/`Key`/`CloseObject` sequencing.
- Important symbols: `JsonDictSerializer`, `JsonArraySerializer`, and `JsonValueSerializer` are thin delegating wrappers; `SerializeJson` is the main entry point that creates the underlying `JsonSerializer`.
- Dependencies: `json_serializer.h`, standard functional/string primitives.
- Integration role: intended to simplify JSON emission in trace-processor utilities while reusing the existing low-level serializer’s escaping and numeric formatting behavior.
- Risks: the wrapper does not add structural validation beyond what `JsonSerializer` already does; all APIs take `std::function`, so heavy use may incur allocations/type-erasure overhead versus templates.
- Study notes: special floating-point handling is not implemented here explicitly; it comes from the underlying `JsonSerializer`, which the unit test relies on.

## `sources/perfetto/src/trace_processor/util/simple_json_serializer.h`
- Purpose: public high-level JSON serialization API using nested callbacks for values, objects, and arrays.
- Important symbols: `SerializeJson`, `JsonDictSerializer::{AddNull/AddBool/AddInt/AddUint/AddDouble/AddString/AddDict/AddArray/Add}`, `JsonArraySerializer::{Append...}`, and rvalue-only `JsonValueSerializer::{Write...}`.
- Dependencies: exposes `JsonSerializer` only indirectly by including its header and storing a reference internally.
- Integration role: ergonomic builder for callers producing structured JSON in one expression, especially when nesting is dynamic or conditionally assembled.
- Risks: because serializers are non-copyable wrappers around a shared `JsonSerializer&`, misuse after callback boundaries would be invalid though the API shape discourages it; no pretty-print configuration is exposed here, so callers get whatever the default `JsonSerializer` constructor does.
- Study notes: the rvalue-qualified `JsonValueSerializer` API nudges callers into one-shot writes and avoids ambiguous reuse of a partially written value.

## `sources/perfetto/src/trace_processor/util/simple_json_serializer_unittest.cc`
- Purpose: validates end-to-end wrapper behavior for primitive values, escaping, nested arrays/dicts, large unsigned integers, and special double encodings.
- Important symbols: `Complex` covers most of the surface in a single nested builder example; `SpecialDoubles` documents that NaN and infinities serialize as JSON strings.
- Dependencies: GTest/GMock plus `<limits>`/`<cmath>`.
- Integration role: acts as usage documentation for the callback style and confirms that the wrapper preserves low-level serializer semantics.
- Risks: tests only check substrings rather than exact JSON, so ordering/format regressions outside the asserted fragments could slip through; no coverage for generic `Add`/`Append` beyond the top-level `SerializeJson` callback.
- Study notes: the special-double behavior is a contract inherited from `JsonSerializer`, not an RFC-8259 numeric representation.

## `sources/perfetto/src/trace_processor/util/sql_argument.cc`
- Purpose: parses SQL function/delegate argument declarations into typed metadata and converts those types to user-facing or `SqlValue` representations.
- Important symbols: `IsValidName`, `ParseType`, `TypeToHumanFriendlyString`, `TypeToSqlValueType`, `ParseArgumentDefinitions`, and `SerializeArguments`.
- Dependencies: Perfetto status/logging utilities, string helpers, `base::StringView`, and trace-processor `SqlValue` types.
- Integration role: normalization layer between textual SQL declarations and internal typed function signatures; it widens several SQL spellings (`long`, `timestamp`, `duration`, `id`, `uint`, etc.) onto a smaller internal `Type` enum.
- Risks: `IsValidName` uses `isalnum` on plain `char`, which is locale/negative-char sensitive; empty input handling in `ParseArgumentDefinitions` depends on `SplitString` behavior after trimming; `TypeToSqlValueType(kAny)` is fatal by design, so callers must special-case it correctly.
- Study notes: parser output prefixes each argument name with `$`, so `ArgumentDefinition` stores canonical placeholder names rather than raw SQL identifiers.

## `sources/perfetto/src/trace_processor/util/sql_argument.h`
- Purpose: declares SQL argument type system and parsed argument representation for trace-processor SQL features.
- Important symbols: `enum class Type` includes richer logical types than raw `SqlValue::Type`, notably `kBool` and `kAny`; `ArgumentDefinition` stores `$name`, logical `Type`, and optional variadic flag with helpers for `dollar_name()` and `name()`.
- Dependencies: `NullTermStringView`, Perfetto status/logging/basic types, and standard string/vector/optional types.
- Integration role: shared contract for SQL function registration/parsing layers that need typed argument metadata and stable string serialization.
- Risks: variadic semantics are documented but not enforced in this header/parser pair; callers creating `ArgumentDefinition` directly can violate prototype rules unless validated elsewhere.
- Study notes: `name()` returns a view excluding the leading `$`, so both internal and SQL-surface forms are available without extra allocations.

## `sources/perfetto/src/trace_processor/util/sql_argument_unittest.cc`
- Purpose: tests name validation, type parsing, type-to-`SqlValue` mapping, and textual argument-definition parsing.
- Important symbols: helpers `ParseArgsSuccessfully` and `ParseArgsWithFailure` keep the tests focused on contract outcomes.
- Dependencies: GTest/GMock, `SqlValue`, and Perfetto status.
- Integration role: confirms the accepted type vocabulary and the canonical `$name` storage transformation performed by `ParseArgumentDefinitions`.
- Risks: there is no test for `Type::kAny`, variadic arguments, or `SerializeArguments`, so those behaviors are currently specified only by implementation/header comments.
- Study notes: accepted spellings are case-insensitive; invalid separators like `-` and `#` are explicitly rejected in names.

## `sources/perfetto/src/trace_processor/util/sql_bundle.h`
- Purpose: header-only iterator over a packed binary blob of `(path, sql)` entries generated by `tools/gen_amalgamated_sql.py` and embedded as a `constexpr std::array<uint8_t, N>`.
- Important symbols: `SqlBundle`, nested `FileToSql`, and `Iterator`; blob format is documented inline as little-endian `count`, then repeated `(path_size, path\0, sql_size, sql)` tuples.
- Dependencies: only standard array/string-view/cstring primitives plus `PERFETTO_CHECK`.
- Integration role: ABI-ish utility for consuming generated amalgamated SQL assets without separate parsing or allocations; `FileToSql` views point directly into the blob.
- Risks: constructor only checks `size >= 4`; iterator `Advance()` performs unchecked `memcpy` and pointer arithmetic, so malformed/truncated blobs can overrun the provided buffer; stored `count` is not used during iteration, so termination relies entirely on total blob size consistency.
- Study notes: `path` is exposed as NUL-terminated `const char*`, while SQL is `std::string_view`; the code assumes the generator always emits valid trailing NUL for paths.

## `sources/perfetto/src/trace_processor/util/sql_module_doc_parser.cc`
- Purpose: parses Perfetto stdlib SQL modules with Syntaqlite and extracts documentation metadata for tables, views, functions, and macros by correlating AST nodes with attached comments.
- Important symbols: `StripCommentPrefix`, `JoinLineComments`, and `LastBlockStart` normalize statement/field comments; templated `ExtractArgDefList` powers both `ExtractColumns` and `ExtractArgs`; `ExtractMacroArgs`, `GetReturnDescription`, and `ParseStdlibModule` implement object-specific extraction.
- Dependencies: tightly coupled to `syntaqlite_perfetto` AST/node/token/comment APIs, base string utilities, and the data structs from the paired header.
- Integration role: documentation-generation helper for Perfetto SQL stdlib, turning SQL source plus comments into structured metadata while preserving non-fatal parse errors in `ParsedModule::errors`.
- Risks: comment association is heuristic-heavy and tied to current token offsets/layer semantics; `IsInternal` exposes only a leading-underscore rule; parse errors are accumulated and skipped, so callers must inspect `errors` to detect partial results; there is no visible bounds/error checking around many AST downcasts beyond null checks.
- Study notes: statement descriptions intentionally use only the last contiguous line-comment block before `CREATE` to avoid treating license headers as docs. Return descriptions are extracted differently for functions versus macros because macros expose only a text span, not a dedicated return-type node.

## `sources/perfetto/src/trace_processor/util/sql_module_doc_parser.h`
- Purpose: data model and API for extracting structured documentation from one stdlib SQL module file.
- Important symbols: `Column`, `Arg`, `TableOrView`, `Function`, `Macro`, `ParsedModule`, and `ParseStdlibModule`.
- Dependencies: only standard strings/vectors and fixed-width integer types are exposed.
- Integration role: schema for downstream doc tooling or module introspection layers; `exposed` flags let consumers filter internal (`_`-prefixed) objects without reparsing names.
- Risks: types are plain strings with no enum normalization, so downstream consumers must treat them as source-derived text; `ParseStdlibModule` requires input buffer stability only for the duration of the call, but the returned model is fully owning, so no lifetime hazard after return.
- Study notes: `Function::columns` is only meaningful for table functions, and `ParsedModule::errors` is explicitly non-fatal, so successful return does not imply clean parsing.
