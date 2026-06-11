# Research: sources/bpf-next/arch/x86/kernel/verify_cpu.S

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/verify_cpu.S`
Purpose: shared 32-bit assembly routine used during early boot/bring-up to verify required CPU features for long mode and SSE, with vendor-specific MSR fixups.

- Important symbols: local function `verify_cpu`, `SSE_MASK`, `REQUIRED_MASK0/1`, vendor detection logic, `MSR_IA32_MISC_ENABLE`, `MSR_K7_HWCR`.
- Flow: clears risky flags, checks CPUID availability, verifies basic and extended CPUID leaves, tests required feature masks, optionally clears Intel XD-disable, and on AMD may force-enable SSE before retrying.
- Dependencies: included from multiple startup assembly files rather than linked as a standalone object; depends on feature-mask headers and MSR index definitions.
- Integration role: early hard gate before continuing boot or secondary CPU startup; returns `0` in `%eax` on success and `1` on failure.
- Risks: runs in fragile early-boot context, assumes 32-bit execution environment, and mutates MSRs as a side effect.
- Study notes: vendor-specific branches are narrowly scoped; the final success criterion is purely the masked CPUID feature tests plus the SSE retry path for AMD.
