# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- Purpose: DCN4.2 backend. It combines DCN35-style runtime offset init with DCN401-style register-mailbox helpers and boot-option growth.
- Important symbols/configuration: `dmub_srv_dcn42_regs_init()` fills a mutable `regs_dcn42`; boot options include DPia, power, clock, IPS, non-transparent setconfig, PHY access, and bandwidth-allocation flags. It implements reset/boot/window/mailbox/diagnostic/pre-OS info similar to DCN35, plus register inbox0/outbox0 helpers matching the DCN401 transport.
- Dependencies/integration/risk/study notes: selected by `dmub_srv_hw_setup()` for `DMUB_ASIC_DCN42`; includes both `dmub_dcn35.h` and `dmub_dcn401.h`, reflecting explicit reuse. Risks include extensive copy/paste from earlier backends, commented-out `soc_fb_info` use, and the hardcoded assumption that DMUB is always present (`is_supported()` returns true).
