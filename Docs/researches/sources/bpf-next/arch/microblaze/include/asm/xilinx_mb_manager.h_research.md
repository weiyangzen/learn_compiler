# Research: sources/bpf-next/arch/microblaze/include/asm/xilinx_mb_manager.h

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/xilinx_mb_manager.h`
Header for the Xilinx MB manager/TMR error-injection path: `xmb_manager_register()` seeds assembly globals used by the break/reset handlers, `xmb_inject_err()` triggers injection, and `XMB_INJECT_ERR_OFFSET` fixes the injected PC offset at `0x200`. It depends on OF-address types and integrates tightly with `entry.S`; risk is strong coupling to physical addresses, vector layout, and callback ABI.
