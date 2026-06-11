# Research: sources/elfutils/tests/run-readelf-frames.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-frames.sh`
- Purpose: checks `readelf --debug-dump=frames` on an AArch64 binary with `.eh_frame_hdr` and `.eh_frame` content, including PAC/BTI-related unwind opcodes.
- Important mechanics: expected output includes the frame search table plus all CIE/FDE programs; notably exercises `AARCH64_negate_ra_state`, CFA adjustments, and restore sequences.
- Dependencies: `test-subr.sh`, `testfile-gnu-property-note-aarch64` fixture, `readelf`.
- Integration role: validates unwind decoding for AArch64-specific call frame instructions and the table/header view used by debuggers and exception unwinders.
- Risks: exact offsets, FDE counts, and address ranges are fixture-specific; failures may arise from any producer-side change in unwind layout, not only `readelf` bugs.
- Study notes: this script pairs naturally with `run-readelf-n.sh`, since both consume the same AArch64 test binary but inspect different ELF subsystems.
