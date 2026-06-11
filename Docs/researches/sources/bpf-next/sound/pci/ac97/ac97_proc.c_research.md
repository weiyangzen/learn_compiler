# Research: sources/bpf-next/sound/pci/ac97/ac97_proc.c

Source group: `group-004234-cf3c3774cd1e`
Grouped report: `Docs/researches/groups/group-004234-cf3c3774cd1e_research.md`

## `sources/bpf-next/sound/pci/ac97/ac97_proc.c`
Purpose: `/proc` introspection for AC'97 buses/codecs. It prints decoded capability, routing, SPDIF, modem, and raw-register state, with optional debug write access.

Important symbols/configuration: `snd_ac97_proc_read_main()` is the main formatted dump; `snd_ac97_proc_read_functions()` decodes function-select/sense info for rev 2.3+ codecs; `snd_ac97_proc_regs_read[_main]()` prints raw register values. `snd_ac97_proc_init()` and `snd_ac97_bus_proc_init()` create per-codec and per-bus proc entries; `CONFIG_SND_DEBUG` enables `snd_ac97_proc_regs_write()` for direct register poking.

Dependencies: ALSA proc/info API, AC'97 register helpers, `ac97_local.h`, and many capability constants from `sound/ac97_codec.h` / `ac97_id.h`. Uses `page_mutex` because many dumps temporarily switch AC'97 pages or AD18xx codec selection.

Integration role: debugging and field-diagnostics surface. It is especially important for board-quirk work because the patch layer above makes many hidden routing/capability changes that this proc output reveals.

Risks: proc reads are not purely passive; they write function/page/select registers during probing and restore them afterward, so correctness depends on that restoration path. Raw proc writes under `CONFIG_SND_DEBUG` can desynchronize software expectations from real board configuration if used carelessly.

Study notes: AD18xx multi-codec handling is special-cased in both normal and raw-reg views. The SPDIF report path also knows about nonstandard Cirrus and Yamaha register layouts, mirroring quirks from `ac97_patch.c`.
