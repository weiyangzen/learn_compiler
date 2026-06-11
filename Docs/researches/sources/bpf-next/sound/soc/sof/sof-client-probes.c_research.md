# Research: sources/bpf-next/sound/soc/sof/sof-client-probes.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client-probes.c`
- Purpose: auxiliary SOF client driver that exposes probe extraction as a compressed-capture DAI plus debugfs controls for listing/adding/removing probe points.
- Important symbols/config: `sof_probes_enabled` module param gates the entire feature; `sof_probes_compr_*()` bridge ALSA compressed-stream callbacks to platform `host_ops` and IPC-specific `ipc_ops`; `SOF_PROBES_INVALID_NODE_ID` tracks extractor availability; runtime PM autosuspend is set to 3000 ms.
- Dependencies/integration/risks: depends on SOF client core helpers, ASoC card/component registration, IPC3/IPC4-specific `ipc*_probe_ops`, and debugfs. Visible risks: `priv->dfs_points` is assigned twice, so `probe_points` and `probe_points_available` do not have distinct stored dentries and removal cleanup is incomplete; probe-point writes trust `parse_int_array_user()` layout to match packed `struct sof_probe_point_desc`.
