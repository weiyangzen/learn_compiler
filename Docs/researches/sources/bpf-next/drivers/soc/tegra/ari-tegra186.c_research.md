# Research: sources/bpf-next/drivers/soc/tegra/ari-tegra186.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/tegra/ari-tegra186.c`
- Purpose/integration: Early Tegra186 panic-time MCA dump helper; registers a panic notifier that uses secure monitor calls to read uncore machine-check banks and print status/address/misc registers.
- Key details/risks: `read_uncore_mca()` issues `SMC_SIP_INVOKE_MCE | MCE_SMC_READ_MCA`, `bank_names[]` labels six banks, and `tegra186_ari_init()` only activates on `"nvidia,tegra186"`. Risk is that this path only runs during panic and assumes the firmware SMC interface is alive and compatible, so failures here reduce diagnosability rather than normal functionality.
