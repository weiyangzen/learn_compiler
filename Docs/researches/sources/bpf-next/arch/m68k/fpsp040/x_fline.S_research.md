# Research: sources/bpf-next/arch/m68k/fpsp040/x_fline.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/x_fline.S`
Handles vector-11 F-line exceptions, distinguishing real illegal F-line traps, unimplemented FPSP operations, and the special case of `FMOVECR` with nonzero EA that must be converted into an unimplemented-instruction style flow. It depends on `fpsp_unimp`, `uni_2`, `mem_read`, `real_fline`, and `fpsp_fmt_error`; the tricky part is stack-frame surgery in `fix_stack`, which rewrites frame shape/version metadata before re-entering the unimplemented handler.
