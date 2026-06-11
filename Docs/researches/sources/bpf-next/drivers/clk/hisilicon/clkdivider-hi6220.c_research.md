# Research: sources/bpf-next/drivers/clk/hisilicon/clkdivider-hi6220.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clkdivider-hi6220.c`
Purpose: custom divider implementation for Hi6220, mainly to handle a write-mask bit (`mask_bit`) and an auto-generated linear divider table. Key logic is in `hi6220_clkdiv_*` ops and `hi6220_register_clkdiv()`.
Dependencies/integration: used only through `hi6220_clk_register_divider()` in `clk.c` and the Hi6220 SoC clock driver. It reuses generic divider helpers for rate math but wraps MMIO writes and table creation.
Risks/study notes: the divider table is heap-allocated per clock and never freed on successful registration, which is fine for boot-time permanent clocks but worth noting. `set_rate` assumes `divider_get_val()` succeeds and always returns 0 after programming; no readback/ack exists.
