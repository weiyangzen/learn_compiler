# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/ffa.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/ffa.c`
- Purpose: EL2 FF-A proxy for host SMC calls, mainly to stop unsafe host sharing/lending of guest-owned memory while still forwarding supported FF-A traffic to EL3/SPMD.
- Important symbols/config: `kvm_host_ffa_handler()` is the trap entry; `hyp_ffa_init()` allocates proxy TX/RX/descriptor storage; `do_ffa_rxtx_map()`, `do_ffa_mem_xfer()`, `do_ffa_mem_frag_tx()`, `do_ffa_mem_reclaim()`, and `do_ffa_version()` implement the stateful paths; global state is `hyp_buffers`, `host_buffers`, `ffa_desc_buf`, `hyp_ffa_version`, `has_version_negotiated`, `version_lock`.
- Dependencies/integration: relies on SMCCC wrappers (`hyp_smccc_1_2_smc`), FF-A ABI structs/helpers, and pKVM memory ownership helpers such as `__pkvm_host_share_hyp()`, `__pkvm_host_share_ffa()`, `hyp_pin_shared_mem()`. Integrated from `handle_host_smc()` through `kvm_host_ffa_handler()`.
- Risks/study notes: correctness depends on serialized RX/TX buffer use under `host_buffers.lock`; rollback is partial for fragment failures and comments explicitly note pages can get stuck shared; several paths trust SPMD responses enough to continue after minimal validation; version negotiation is one-time global state, so study how it interacts with mixed FF-A clients and firmware quirks.
