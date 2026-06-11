# Research: sources/bpf-next/arch/mips/kernel/octeon_switch.S

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/octeon_switch.S`
Purpose: Octeon-specific context-switch and coprocessor/multiplier state save/restore assembly.

Key symbols/configuration: `resume`, `octeon_cop2_save/restore`, placeholder-patched `octeon_mult_save/restore` plus versioned implementations for Octeon II/III, and optional CVMSEG save path gated by `CONFIG_CAVIUM_OCTEON_CVMSEG_SIZE`.

Dependencies/integration: tied to `thread_struct` offsets, CP0 `CvmMemCtl`/status, Octeon COP2 crypto/CRC/LLM state layout, multiplier register file conventions, and general scheduler context switching.

Risks/study notes: this is deeply CPU-revision-specific; pass1 vs later Octeon and Octeon III diverge in COP2 state layout. Save/restore ordering matters for privileged state and user-access gating of CVMSEG.
