# Research: sources/bpf-next/drivers/soc/bcm/brcmstb/biuctrl.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/bcm/brcmstb/biuctrl.c`
- Purpose: early Broadcom STB CPU BIU tuning for supported CPUs/SoCs. It maps the `brcm,brcmstb-cpu-biu-ctrl` block, selects a register layout by CPU compatible, then configures MCP credits/write pairing and RAC prefetch.
- Important symbols: `cpubiuctrl_regs` selects one of `b15_cpubiuctrl_regs`, `b53_cpubiuctrl_regs`, `b53_cpubiuctrl_no_wb_regs`, `a72_cpubiuctrl_regs`; `cbc_readl/cbc_writel` gate access on unavailable offsets and `CONFIG_CACHE_B15_RAC`; `mcp_write_pairing_set()`, `a72_b53_rac_enable_all()`, `mcp_a72_b53_set()` implement the platform tuning.
- Dependencies/integration: depends on DT discovery (`of_find_compatible_node`, `of_get_cpu_node`), family ID helpers from `linux/soc/brcmstb/brcmstb.h`, and registers as `early_initcall`. Optional suspend/resume preservation is wired through `syscore_ops` under `CONFIG_PM_SLEEP`.
- Risks: global state (`cpubiuctrl_base`, `cpubiuctrl_regs`) assumes one matching instance; unsupported CPU compatibles abort setup; hardcoded family whitelist in `a72_b53_mach_compat` constrains tuning; register save/restore loops over all logical slots, so `cbc_readl()` returning `-1` for unsupported regs is an intentional but easy-to-misread behavior.
- Study notes: note the special BCM7260 A0 fallback to `b53_cpubiuctrl_no_wb_regs`; A72 RAC setup differs by forcing 256-byte data prefetch distance bits in `RAC_CONFIG1_REG`.
