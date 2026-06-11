# Research: sources/bpf-next/arch/powerpc/include/asm/hmi.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hmi.h`
- Purpose: Hypervisor Maintenance Interrupt support declarations, especially for KVM HV thread coordination.
- Important symbols: `CORE_TB_RESYNC_REQ_BIT`, `MAX_SUBCORE_PER_CORE`, `struct sibling_subcore_state`, wait helpers `wait_for_subcore_guest_exit()` / `wait_for_tb_resync()`, `hmi_handle_debugtrig()`.
- Dependencies/integration: coordination helpers only exist with `CONFIG_KVM_BOOK3S_HV_POSSIBLE`; otherwise no-op stubs are provided.
- Risks/study notes: shared per-core state exists specifically to avoid timebase corruption during HMI handling.
