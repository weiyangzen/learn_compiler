# Research: sources/bpf-next/sound/soc/codecs/cs35l56-sdw.c

Source group: `group-004276-2d43074356e6`
Grouped report: `Docs/researches/groups/group-004276-2d43074356e6_research.md`

## `sources/bpf-next/sound/soc/codecs/cs35l56-sdw.c`
- Purpose: SoundWire binding for CS35L56/55/63 with custom regmap bus operations, SoundWire interrupt plumbing, attachment handling, and PM integration.
- Important symbols/config:
  - Custom regmap bus: `cs35l56_sdw_read()`, `cs35l56_sdw_write()`, `cs35l56_sdw_gather_write()`, `cs35l56_regmap_bus_sdw`. It hides SoundWire little-endian transport behind a big-endian logical regmap and handles OTP “slow reads”.
  - SoundWire state/interrupts: `cs35l56_sdw_ops`, `cs35l56_sdw_interrupt()`, workqueue-based `cs35l56_sdw_irq_work()`, `cs35l56_sdw_update_status()`, `cs35l56_sdw_clk_stop()`.
  - Attach/init path: `cs35l56_sdw_probe()`, `cs35l56_sdw_init()`, `cs35l56_sdw_get_unique_id()`.
  - Resume robustness: `cs35l56_sdw_handle_unattach()` handles clock-stop/bus-reset detachment cases before register access.
- Dependencies: SoundWire core APIs, regmap, workqueues, runtime PM, and shared CS35L56 core helpers such as `cs35l56_init()`, `cs35l56_irq()`, `cs35l56_runtime_resume_common()`.
- Integration role: transport adaptation layer with substantial logic because SoundWire framing, paging, endianness, attach/detach, and interrupt delivery all differ from I2C/SPI.
- Risks:
  - Endianness handling is subtle but critical; incorrect swabbing would corrupt firmware controls or DSP memory transfers.
  - OTP registers require a different late-read path through bridge status polling; timing failures here can look like random regmap faults.
  - IRQ handling intentionally defers codec IRQ service to workqueue context while holding/releasing runtime PM refs; imbalance would deadlock suspend.
  - Reattach/clock-stop handling depends on `initialization_complete` timing and avoiding false `regcache_mark_dirty()`.
- Study notes: this is the richest CS35L56 transport file. The comment above `cs35l56_regmap_bus_sdw` explains the core design constraint; start there, then follow attach/interrupt/resume flows.
