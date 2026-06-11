# Research: sources/bpf-next/sound/soc/sof/sof-priv.h

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-priv.h`
- Purpose: central private SOF core header defining `struct snd_sof_dev`, DSP ops, IPC ops, debug/PM helpers, firmware-loading hooks, and many inline utility shims.
- Important symbols/config: debug flags such as `SOF_DBG_VERIFY_TPLG`, `SOF_DBG_DISABLE_MULTICORE`, and `SOF_DBG_DSPLESS_MODE` materially change behavior; `struct snd_sof_dsp_ops` and `struct sof_ipc_ops` are the major transport/IPC vtables; `struct snd_sof_dev` aggregates IPC, topology, debugfs, PM, client, and firmware state.
- Dependencies/integration/risks: this is the subsystem’s internal contract surface and couples almost every SOF source file. Study notes: the `CONFIG_SND_SOC_SOF_CLIENT` block shows the optional client framework boundary; callers need to respect which hooks are mandatory vs optional, since many operations are nullable.
