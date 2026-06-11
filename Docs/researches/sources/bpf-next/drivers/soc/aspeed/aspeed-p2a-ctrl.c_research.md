# Research: sources/bpf-next/drivers/soc/aspeed/aspeed-p2a-ctrl.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/aspeed/aspeed-p2a-ctrl.c`
- Purpose: misc-device driver controlling the ASPEED P2A bridge that exposes BMC memory to the host through VGA/P2A windows.
- Important symbols: `struct aspeed_p2a_ctrl`, per-user tracking `struct aspeed_p2a_user`, ioctls `ASPEED_P2A_CTRL_IOCTL_SET_WINDOW` / `GET_MEMORY_CONFIG`, region tables in `ast2400_model_data` and `ast2500_model_data`.
- Dependencies/config: parent syscon regmap, optional reserved memory for mmap, miscdevice, mutex-based reference tracking across readers and read-writers.
- Integration role: userspace control plane for enabling read-only bridge access or turning specific address regions read-write.
- Risks: bridge exposure is highly security-sensitive; region access is reference-counted per user but not persisted beyond process lifetime; no clock gating/runtime PM here, just register control.
- Study notes: read-only mode merely enables the bridge, while read-write mode additionally clears protection bits for overlapping configured regions.
