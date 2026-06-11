# Research: sources/bpf-next/tools/perf/arch/x86/tests/regs_load.S

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/regs_load.S`
- Purpose: assembly helper that snapshots the current register state into a caller-supplied buffer for x86 perf tests.
- Important symbols/configuration: fixed byte offsets (`AX`..`R15`) define the serialized layout. `SYM_FUNC_START(perf_regs_load)` has separate 64-bit and 32-bit implementations under `HAVE_ARCH_X86_64_SUPPORT`.
- Core behavior: stores general-purpose registers, computes a call-adjusted stack pointer (`SP`) by skipping the current return address, stores the saved return address as `IP`, and zero-fills segment/flag slots rather than reading actual CPU state.
- Dependencies: Linux linkage macros from `<linux/linkage.h>` and the consumer’s expected register-buffer layout.
- Integration role: provides a predictable ABI boundary from C tests into raw register capture without depending on compiler register allocation or unwind metadata.
- Risks: the layout is hard-coded and must match the consuming C-side struct exactly. Segment registers and flags are not real values here, only placeholders, so tests must not over-interpret them. The 32-bit version temporarily repurposes stack/register state to recover `%edi`, which is subtle but intentional.
- Study notes: this is a serialization shim, not a full architectural context capture. The `.note.GNU-stack` trailer is important for non-executable stack linkage hygiene.
