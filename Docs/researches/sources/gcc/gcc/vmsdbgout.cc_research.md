# Research: sources/gcc/gcc/vmsdbgout.cc

## Purpose
`vmsdbgout.cc` emits GCC debug information in the legacy VMS Debug Symbol Table format. It implements the `gcc_debug_hooks` backend for VMS debug output, records function/file/line metadata during compilation, serializes module/routine/line/source-correlation records into a `.vmsdebug` section, and can forward corresponding events to DWARF2 hooks when GCC is configured to emit both formats.

## Important APIs/Data Structures
- Top-level hook table: `const struct gcc_debug_hooks vmsdbg_debug_hooks`.
- Per-file/per-line tracking:
  - `dst_file_info_entry` and `file_info_table`
  - `dst_line_info_entry` and `line_info_table`
  - `funcnam_table` and `funcnum_table`
- Core writers:
  - `write_debug_header`, `write_debug_addr`, `write_debug_data1/2/4/8`, `write_debug_delta4`, `write_debug_string`
  - Record writers `write_modbeg`, `write_modend`, `write_rtnbeg`, `write_rtnend`, `write_pclines`, `write_srccorr`, `write_srccorrs`
- Hook implementations:
  - lifecycle: `vmsdbgout_init`, `vmsdbgout_finish`, `vmsdbgout_early_finish`, `vmsdbgout_assembly_start`
  - source/function/block events: `vmsdbgout_begin_function`, `vmsdbgout_source_line`, `vmsdbgout_begin_prologue`, `vmsdbgout_end_prologue`, `vmsdbgout_begin_epilogue`, `vmsdbgout_end_epilogue`, `vmsdbgout_begin_block`, `vmsdbgout_end_block`
- Filename/stat helpers:
  - `full_name`, `lookup_filename`, `vmsdbgout_write_source_line`
  - `vms_file_stats_name`
  - VMS-specific conversion helpers under `#ifdef VMS`

## Control Flow
1. `vmsdbgout_init` runs at compilation start. It records the primary filename, initializes file/function/line tables, chooses the VMS language code from `lang_hooks.name`, builds the producer string from `version_string`, and preloads the primary file into the file table.
2. As compilation proceeds, hook callbacks record structure:
   - `vmsdbgout_begin_function` appends the function name and current function number.
   - `vmsdbgout_source_line` and `vmsdbgout_write_source_line` allocate line table entries, intern filenames through `lookup_filename`, and update each file's `max_line`.
   - Prologue/epilogue and block hooks emit internal labels so later `.vmsdebug` records can describe PC ranges. Some of these hooks also force line records because VMS PCA expects every code range to map to a file/line.
3. `lookup_filename` caches the last lookup, scans existing file entries, grows the table when needed, and enriches new entries with VMS creation date/size/record-format metadata from `vms_file_stats_name`.
4. At finish time, `vmsdbgout_finish` emits a text-end label, switches to the `.vmsdebug` section, then serializes records in a size-first pattern:
   - first call each writer with `dosizeonly=1` to compute lengths,
   - then call again with `dosizeonly=0` to emit bytes/addresses/strings.
   It outputs module begin, routine begin/end pairs for every recorded function, line mappings, optional source-correlation records for non-terse debug, and finally module end.
5. When `write_symbols == VMS_AND_DWARF2_DEBUG`, nearly every hook forwards to the matching DWARF2 hook so both debug formats are produced.

## Dependencies
- Compiled only under `VMS_DEBUGGING_INFO`.
- Depends on GCC debug infrastructure (`debug.h`, `langhooks.h`, `flags.h`, `function.h`, `target.h`, `output.h`, `rtl.h`, `tree.h`).
- Uses `vmsdbg.h` as the format schema.
- Includes `varasm.h`, `file-prefix-map.h`, and `version.h`; the source-correlation writer remaps filenames through `remap_debug_filename`.
- VMS builds include RMS/STARLET headers and DECC path conversion helpers; non-VMS builds synthesize some file metadata constants.

## Integration Points
- The file is GCC's VMS-specific implementation of the generic debug hook interface.
- Dual-output mode integrates tightly with `dwarf2_debug_hooks`.
- Emission uses assembler output hooks/macros such as `ASM_OUTPUT_DEBUG_DATA*`, `ASM_OUTPUT_DEBUG_ADDR`, `ASM_GENERATE_INTERNAL_LABEL`, and target internal-label helpers.
- Function numbering comes from `current_function_funcdef_no`, tying the emitter to GCC's current function state.
- Source file records incorporate debug filename remapping, so reproducible-build path rewriting affects VMS output too.

## Risks
- The serialization path is highly format-specific and manually packed. Record lengths must stay exactly synchronized with the data emitted in the second pass.
- The emitter assumes line/file table entry zero is unused and many paths index from one; off-by-one mistakes would corrupt line mappings.
- `write_pclines` and `write_srccorr` encode line/source streams with a mix of absolute and delta commands; logic errors here would produce hard-to-debug debugger failures rather than obvious compiler crashes.
- Several hooks are intentionally "not implemented in VMS Debug" and only forward to DWARF when dual-output mode is enabled; feature gaps are therefore explicit.
- The file has platform bifurcation between real VMS filesystem metadata collection and non-VMS fallback values, so behavior differs materially by build target.

## Test/Build Signals
- No selftests are defined in this file.
- Strong build gating comes from `#ifdef VMS_DEBUGGING_INFO` and the large set of target/debug macros it depends on.
- Correctness signals are end-to-end: successful assembly emission, debugger consumption of `.vmsdebug`, and coexistence with DWARF2 hooks in mixed-output mode.
