# Research: sources/bpf-next/arch/mips/include/asm/mach-ath79/ath79.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/ath79.h`
Common ATH79 platform identity and reset/PLL access header. It defines `enum ath79_soc_type`, global SoC identity variables, many `soc_is_*()` helpers, DDR/PCI setup prototypes, and small MMIO helpers for `ath79_pll_base` and `ath79_reset_base`. Dependencies are generic MMIO/types; integration role is the lightweight platform API used by ATH79 init and drivers to branch on SoC model and access reset/clock blocks. Risks/study notes: all SoC tests are enum-driven, so correctness depends on earlier detection code setting `ath79_soc`/`ath79_soc_rev`.
