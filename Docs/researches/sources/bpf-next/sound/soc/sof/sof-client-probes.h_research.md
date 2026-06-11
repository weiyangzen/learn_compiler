# Research: sources/bpf-next/sound/soc/sof/sof-client-probes.h

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client-probes.h`
- Purpose: shared interface for SOF probe clients, defining host-side callbacks, IPC callback table, probe-point descriptor layout, and private per-client state.
- Important symbols/config: `struct sof_probes_host_ops` abstracts host DMA/compress handling; `struct sof_probes_ipc_ops` abstracts firmware probe IPC; `struct sof_probe_point_desc` is `__packed`, so layout matters for userspace/debugfs payload parsing.
- Dependencies/integration/risks: ties probe client code to `sof_client_dev`, ALSA compressed streams, and IPC3/IPC4 backends via `ipc3_probe_ops`/`ipc4_probe_ops`. The enum spelling `PROBES_INFO_AVAILABE_PROBES` is preserved in code and should be treated as API surface inside this subsystem.
