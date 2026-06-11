# Research: sources/bpf-next/arch/m68k/fpsp040/sto_res.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/sto_res.S`
Contains result-routing helpers `sto_res` and `sto_cos` that copy `fp0` or `fp1` into the architectural destination selected from `CMDREG1B`, including dynamic-register-mask writes for `fp4`-`fp7`. It depends on `fpsp.h` stack/register save slots like `USER_FP0`..`USER_FP3`; integration-wise this is the final handoff after emulation, and the main risk is silent misdelivery if the bitfield extraction offsets for result destinations are wrong.
