# Research: sources/bpf-next/scripts/kconfig/qconf.cc

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/qconf.cc`
Purpose: Qt GUI frontend for Kconfig, including tree widgets, split/single/full views, search window, config info pane, editing, persistence, and menu navigation. Key classes/functions: `ConfigSettings`, `ConfigItem`, `ConfigItemDelegate`, `ConfigList`, `ConfigInfoView`, `ConfigSearchWindow`, `ConfigMainWindow`, `fixup_rootmenu()`, `main()`. Dependencies: Qt Widgets/Core APIs, Kconfig core (`lkc.h`, `menu_*`, `sym_*`, `conf_*`), icon assets path under `scripts/kconfig/icons/`. Integration role: high-level graphical consumer of the Kconfig model; reads/writes configs, reacts to symbol changes, exposes debug/dependency info, and provides search/link navigation. Risks/study notes: `menu->data` is reused to chain `ConfigItem` instances, so UI state is embedded into core menu nodes; `fixup_rootmenu()` mutates menu flags for presentation; watch mode-dependent hiding rules in `ConfigList::updateMenuList()`.
