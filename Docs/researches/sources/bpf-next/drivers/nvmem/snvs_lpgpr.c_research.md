# Research: sources/bpf-next/drivers/nvmem/snvs_lpgpr.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/snvs_lpgpr.c`
NVMEM wrapper around i.MX SNVS low-power GPR registers, with per-SoC register layout in `snvs_lpgpr_cfg`. Reads/writes use regmap bulk ops at 4-byte stride, and writes first check `HPLR`/`LPLR` lock bits (`IMX_GPR_SL`, `IMX_GPR_HL`) to reject writes with `-EPERM`. Visible risk: `struct snvs_lpgpr_priv` contains `struct device_d *dev`, which is suspicious in kernel context and would be a compile-time problem unless defined elsewhere.
