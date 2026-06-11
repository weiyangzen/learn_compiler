# Research: sources/bpf-next/arch/mips/kernel/relocate_kernel.S

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/relocate_kernel.S`
Purpose: Kexec relocation trampoline that copies pages to final destinations and jumps into the new kernel, with SMP secondary wait support.

Important symbols/configuration: `relocate_new_kernel`, `kexec_smp_wait`, exported data slots `kexec_args`, `secondary_kexec_args`, `kexec_start_address`, `kexec_indirection_page`, `kexec_flag`, `relocate_new_kernel_size`.

Dependencies/integration: Uses kexec page-list encoding bits (destination/indirection/done/source), page-size copy loop, and platform-specific sync/ICache flushing before final jump.

Risks: Runs in minimal environment; any corruption in indirection entries or relocation math bricks the handoff. SMP path depends on relocated `kexec_flag` address reconstruction via local PC-relative arithmetic.

Study notes: This is separate from boot-time KASLR relocation; it is the runtime kexec transition stub.
