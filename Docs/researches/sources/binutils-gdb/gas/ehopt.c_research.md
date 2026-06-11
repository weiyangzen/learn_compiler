# Research: sources/binutils-gdb/gas/ehopt.c

Source group: `group-000209-4a0ea0469bdb`
Grouped report: `Docs/researches/groups/group-000209-4a0ea0469bdb_research.md`

## `sources/binutils-gdb/gas/ehopt.c`
- Purpose: late-stage optimizer for GCC-generated `.eh_frame`/`.debug_frame` data, mainly shrinking `DW_CFA_advance_loc4` encodings when final PC deltas are small.
- Important symbols/configuration: `struct cie_info` caches CIE code-alignment and augmentation facts; `struct frame_data` and `enum frame_state` implement a streaming recognizer over emitted FDE/CIE fields. `check_eh_frame` is the interception point, and `eh_frame_estimate_size_before_relax` / `eh_frame_relax_frag` / `eh_frame_convert_frag` implement the `rs_cfa` relaxation lifecycle.
- Dependencies: uses GAS frag machinery (`frag_var`, `frag_grow`, `fragS`), section/frag chains from `subsegs.h`, and DWARF constants from `dwarf2.h`. It also depends on target hooks like `md_number_to_chars` and optional `md_allow_eh_opt`.
- Integration role: sits between expression emission and final relaxation. It recognizes known frame-record layouts while assembly is emitted, converts optimizable cases into special frags, then resolves them after symbol values stabilize.
- Risks: intentionally brittle. The parser assumes a very specific CIE/FDE field order, version 1 CIEs, limited augmentation handling, and only a few expression forms. If compiler emission changes, optimization silently stops or falls into `state_error`.
- Study notes: the core path is `check_eh_frame` state transitions plus `get_cie_info`. The later relax/convert helpers are straightforward once you understand `fr_subtype` packing: high bits carry code alignment, low 3 bits carry chosen payload size.
