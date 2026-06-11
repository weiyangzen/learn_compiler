# Research: sources/bpf-next/sound/soc/sof/sof-of-dev.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-of-dev.c`
- Purpose: OF/DT platform entrypoint for SOF devices, wiring platform match data, deprecated firmware/topology override params, PM ops, and core probe/remove/shutdown calls.
- Important symbols/config: `sof_of_pm` exports prepare/complete plus system/runtime PM hooks; `sof_of_probe_complete()` enables runtime PM only after successful probe; module params `fw_path`, `fw_filename`, `tplg_path`, `tplg_filename` are explicitly deprecated.
- Dependencies/integration/risks: depends on `struct sof_dev_desc`, `snd_sof_pdata`, and `snd_sof_device_probe()`. Runtime PM is intentionally deferred until the core signals probe completion, so failures before that point should not expect PM state to exist.
