# Research: sources/gcc/gcc/lto-streamer.cc

## Purpose
`lto-streamer.cc` contains cross-cutting utilities shared by the LTO reader and writer. It centralizes tag-to-name decoding for diagnostics, section-name synthesis, statistics reporting, common streamer initialization, the pass gate used by LTO streaming passes, version validation, and registration of tree/location hooks into GCC's generic streamer layer.

## Important APIs and Data Structures
- Global state:
  `lto_stats` stores cumulative streaming statistics,
  `section_name_prefix` holds the ELF section prefix,
  `lto_stream_offload_p` marks offload-streaming mode,
  `streamer_dump_file` enables human-readable tracing.
- `lto_tag_name(enum LTO_tags)` converts serialized tags into readable names. It handles tree-coded tags, gimple-coded tags, and the explicit non-tree/non-gimple LTO tags.
- `lto_get_section_name(int section_type, const char *name, int node_order, lto_file_decl_data *f)` produces stable section names for functions and non-function sections, including uniquing logic based on file IDs, random seeds, WPA/LTRANS mode, and option-section exceptions.
- `print_lto_report(const char *s)` prints `lto_stats` contents, including object counts, per-tree-code counts, compression ratios, output file counts, and per-section sizes.
- `lto_streamer_init()` runs common streamer validation through `streamer_check_handled_ts_structures()` when checking is enabled.
- `gate_lto_out()` is the shared gate for LTO output passes, requiring active LTO/offload mode and no front-end errors.
- `lto_check_version()` enforces `LTO_major_version`/`LTO_minor_version` compatibility.
- `lto_streamer_hooks_init()` installs `lto_output_tree`, `lto_input_tree`, `lto_input_location`, `lto_output_location`, and `lto_output_location_and_block` into the generic `streamer_hooks` table.

## Control Flow
- Most execution starts from callers in the reader/writer:
  `lto_streamer_init()` is called during reader and writer startup,
  `gate_lto_out()` is queried by streaming passes,
  `lto_streamer_hooks_init()` binds LTO-specific tree and location handlers into the shared streamer infrastructure.
- When section emission is needed, writer code calls `lto_get_section_name()` before `lto_begin_section()`. The function chooses one of three naming paths:
  function body sections derive from symbol name plus `node_order`,
  known non-function sections use `lto_section_name[section_type]`,
  invalid section types raise `internal_error`.
- Diagnostics flow through `lto_tag_name()` and `print_lto_report()`. The former supports precise reader/writer error messages; the latter turns accumulated counters into a summarized LTO report at phase boundaries.
- Format compatibility is guarded early by `lto_check_version()`, which terminates with `fatal_error` on mismatch.

## Dependencies
- Includes show this file sits at the seam between generic GCC streaming and LTO-specific machinery: `tree.h`, `gimple.h`, `tree-streamer.h`, `cgraph.h`, `lto-streamer.h`, `toplev.h`, and `lto-section-names.h`.
- It depends on global compiler mode flags such as `flag_ltrans`, `flag_wpa`, `flag_lto`, `flag_generate_lto`, `flag_generate_offload`, and `seen_error()`.
- Section naming also depends on `lto_section_name[]`, random-seed generation, and per-file IDs supplied through `lto_file_decl_data`.

## Integration Points
- Writer-side integration: every emitted LTO section depends on `lto_get_section_name()`, so this file controls external section identity and incremental-LTO stability behavior.
- Reader and writer hook integration: `lto_streamer_hooks_init()` connects LTO serialization routines to GCC's generic streamer interface, making this file a key bootstrap point.
- Diagnostics integration: `lto_tag_name()` is consumed by validation helpers and error paths elsewhere in the subsystem.
- Reporting integration: `print_lto_report()` exposes aggregated counters for LTO, WPA, and LTRANS phases.

## Risks
- Section-name stability is subtle. The logic intentionally treats option sections, WPA, LTRANS, merged objects, and incremental LTO differently; changing it can break tooling expectations or cacheability.
- `lto_tag_name()` is part of failure diagnostics. Missing updates when adding new tags will not corrupt the stream directly, but they will degrade debugging quality and can hide which record actually failed.
- Versioning is binary and strict. Any incompatibility immediately becomes a fatal input error.
- Hook installation is global. If `lto_streamer_hooks_init()` is skipped or called with conflicting assumptions, the generic streamer layer can dispatch to the wrong tree/location handlers.

## Test/Build Signals
- `lto_streamer_init()` performs a checking-mode structural consistency check between streamer handling code and GCC tree structure definitions, which is an explicit internal correctness signal.
- `lto_check_version()` is the main runtime compatibility test for on-disk bytecode.
- `print_lto_report()` exposes numerous counters and compression ratios, which function as observability signals for regression analysis.
- `gate_lto_out()` prevents output activity when compilation has already failed, which is a build-pipeline guard rather than a serialization detail.
