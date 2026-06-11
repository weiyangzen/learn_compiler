# Research: sources/bpf-next/drivers/i2c/muxes/i2c-demux-pinctrl.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-demux-pinctrl.c`
- Purpose: pinctrl-driven “demux” that switches which upstream master is active and exposes the current choice as a single synthetic adapter plus sysfs controls.
- Important symbols: `struct i2c_demux_pinctrl_priv`, `i2c_demux_activate_master()`, `i2c_demux_deactivate_master()`, `current_master`/`available_masters` sysfs attributes.
- Configuration/data flow: probe reads multiple `i2c-parent` phandles and `i2c-bus-name`; per-channel `of_changeset`s force one parent node `status = "ok"` at a time before fetching the active adapter and selecting the matching pinctrl state.
- Dependencies: OF dynamic changesets, pinctrl, runtime PM helpers, and core adapter add/del APIs.
- Integration role: unlike normal muxes, it swaps the backing master adapter itself rather than selecting a downstream channel on one master.
- Risks: runtime DT mutation and adapter replacement are invasive; error paths must revert changesets and drop adapter refs cleanly; sysfs-triggered master changes can invalidate assumptions in users.
- Study notes: the distinction between “mux” and “demux” here is architectural: one exposed bus, multiple potential parents.
