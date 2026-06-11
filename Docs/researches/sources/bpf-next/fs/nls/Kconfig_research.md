# Research: sources/bpf-next/fs/nls/Kconfig

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nls/Kconfig`
- Purpose: declares the kernel configuration menu for Native Language Support and a long set of per-charset tristate options.
- Important symbols/configuration: `menuconfig NLS`; `config NLS_DEFAULT` free-form default charset string; many `CONFIG_NLS_CODEPAGE_*`, `CONFIG_NLS_ISO8859_*`, `CONFIG_NLS_MAC_*`, `CONFIG_NLS_UTF8`; hidden `CONFIG_NLS_UCS2_UTILS`.
- Dependencies: guarded by `if NLS`; object selection is completed in `fs/nls/Makefile`.
- Integration role: enables filesystem modules to request NLS backends and lets integrators choose which tables build in or as modules.
- Risks: `NLS_DEFAULT` is stringly typed and, per help text, invalid values silently fall back to the built-in NLS compatible with ISO-8859-1; there is no visible Kconfig validation tying the string to enabled suboptions.
- Study notes: use this with the Makefile to map config symbols to module object names and user-visible module names.
