# Research: sources/binutils-gdb/gold/plugin.h

Source group: `group-000440-15220b84a3bb`
Grouped report: `Docs/researches/groups/group-000440-15220b84a3bb_research.md`

## `sources/binutils-gdb/gold/plugin.h`

- **Purpose:** Declares the plugin subsystem types: `Plugin`, `Plugin_manager`, `Pluginobj`, `Sized_pluginobj`, and the `Plugin_hook` task.
- **Important symbols/configuration:**
  - `Plugin` holds the DSO handle, plugin options, and registered hook function pointers.
  - `Plugin_manager` is the stateful coordinator: plugin list, handle-indexed object table, deferred layout list, rescannables, undefined symbols, replacement-phase flags, workqueue/task context, extra library search path, lazy lock, defsym tracking, and optional recorder.
  - `Pluginobj` extends `Object` to represent a plugin-claimed input with externally supplied symbol metadata (`nsyms_`, `syms_`, `symbols_`) and COMDAT retention memoization.
  - `Sized_pluginobj<size,big_endian>` provides target-sized overrides required by `Object`, though many section-oriented methods are intentionally unsupported for plugin placeholders.
  - `Plugin_hook` is the workqueue task that triggers the “all symbols read” event and queues `Plugin_finish`.
- **Dependencies:** Pulls in `object.h`, `plugin-api.h`, and `workqueue.h`; forward-declares most linker subsystems to keep header weight manageable.
- **Integration role:** Establishes the public internal interface used by option parsing, read-symbol tasks, archive handling, and final cleanup. Other subsystems interact through `Plugin_manager` rather than directly through plugin ABI details.
- **Risks:** This interface exposes several phase-sensitive methods (`claim_file`, `get_input_file`, `release_input_file`, `add_input_file`) whose correctness depends on sequencing maintained elsewhere. `Pluginobj::elfsize()`/`is_big_endian()` and many `Sized_pluginobj` section methods are declared but effectively invalid for placeholder objects, so accidental generic use is hazardous.
- **Study notes:** Read this header to understand ownership and phases. The `Plugin_manager` field list is especially helpful for reconstructing runtime flow from the implementation.
