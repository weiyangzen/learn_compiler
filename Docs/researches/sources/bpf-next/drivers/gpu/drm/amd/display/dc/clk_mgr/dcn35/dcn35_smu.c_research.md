# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_smu.c

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_smu.c`
- Purpose: SMU/PMFW message transport and command wrappers for DCN3.5 display clocks.
- Important symbols/configuration:
  - Hardcoded MP1 base segments and `REG()` macros map SMU mailbox registers.
  - `VBIOSSMC_MSG_*` constants define the DCN3.5 command surface: clock programming, watermark/DPM table transfers, idle optimization, Z-state control, IPS query/exit, host-router BW notification.
  - `dcn35_smu_wait_for_response()` polls `MP1_SMN_C2PMSG_91` until it is not `VBIOSSMC_Status_BUSY`.
  - `dcn35_smu_send_msg_with_param()` is the core transaction helper: clear response, write arg, write msg ID, poll, then return `MP1_SMN_C2PMSG_83`.
- Dependencies: `core_types.h`, `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, `dcn35_smu.h`, MP register offset/mask headers, logger macros.
- Integration role: backend used by the DCN3.5 clock manager to program `dispclk`, `dppclk`, `dcfclk`, deep-sleep DCFCLK, DPREFCLK, DTBCLK, watermark table addresses/transfers, and power-management flags.
- Risks:
  - The file explicitly says the MP base/header definitions are temporary, so register mapping drift is a real ABI risk.
  - Error handling is assert-heavy; many failures log and continue rather than surfacing structured status.
  - Mailbox waits can stretch indefinitely when `debug.disable_timeout` is set.
  - Several interfaces round requested KHz up to MHz, so PMFW-visible requests are coarser than software-visible clocks.
  - `dcn35_smu_set_zstate_support()` always sends `VBIOSSMC_MSG_AllowZstatesEntry`, including the “disallow” case, so semantics depend entirely on the parameter bitmask.
  - `dcn35_smu_notify_host_router_bw()` truncates `bw_kbps` to 16-bit Mbps.
- Study notes: unlike `REG_WAIT`, the helper watches for “non-busy” rather than a fixed value, which is why this file bypasses the usual register-wait macros.
