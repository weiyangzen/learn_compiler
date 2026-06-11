# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200wb.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200wb.c`
Purpose: G200WB support with its own register defaults, PLL search/update, and BMC-synchronized output. Important symbols: `mgag200_g200wb_init_registers()`, `mgag200_g200wb_pixpllc_atomic_check()/update()`, device info (`sync_bmc = true`), pipeline init, and device create. Dependencies/integration: forms the base reused by EW3, uses BMC VGA output, and follows the generic CRTC helper path. Risks/study notes: PLL update is the most involved in this subset, with repeated retries, VREF reset, remote-head clock selection, and lock polling; failures are implicit rather than reported.
