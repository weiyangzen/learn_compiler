# Research: sources/bpf-next/arch/m68k/fpsp040/tbldo.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/tbldo.S`
Defines `tblpre`, the opcode/stag dispatch table for FPSP unimplemented-function emulation, mapping 7-bit opcodes plus 3-bit source tag classes to concrete handlers or generic error paths. Dependencies are nearly the entire FPSP symbol surface (`ssin`, `stanh`, `pmod`, `src_nan`, `serror`, etc.); its integration role is central dispatch for `do_func`, and the main study note is that table correctness is ABI-critical because a wrong slot silently routes one instruction/tag combination to the wrong emulation or exception behavior.
