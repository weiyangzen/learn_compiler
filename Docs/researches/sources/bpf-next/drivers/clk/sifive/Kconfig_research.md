# Research: sources/bpf-next/drivers/clk/sifive/Kconfig

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/sifive/Kconfig`
Adds the SiFive clock driver menu and the `CLK_SIFIVE_PRCI` option. The important configuration detail is that PRCI support selects reset-controller infrastructure and the Analog Bits WRPLL helper library, and defaults on for `ARCH_SIFIVE`. Integration role is purely build-time enablement for the PRCI driver; risk is minimal aside from hidden dependency on the WRPLL library for rate programming.
