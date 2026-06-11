# Research: sources/bpf-next/drivers/clk/imx/clk-pfdv2.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-pfdv2.c`
- Purpose: second-generation PFD helper with separate valid-bit polling and spinlock-protected updates.
- Important symbols: `clk_pfdv2`, global `pfd_lock`, `clk_pfdv2_wait()`, `clk_pfdv2_set_rate()`, `imx_clk_hw_pfdv2()`.
- Dependencies: `clk.h`, `readl_poll_timeout`, PFDv2 register format with per-lane gate/valid/fraction bits.
- Integration role: reusable backend for SoCs like i.MX8ULP CGC PLL domains.
- Risks/study notes: `set_rate()` force-disables HW-enabled-but-SW-untracked PFDs before reprogramming; `determine_rate()` considers only three parent-rate candidates including hardcoded 480/528 MHz, which is deliberate but restrictive.
