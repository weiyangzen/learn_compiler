# Research: sources/bpf-next/net/bluetooth/hci_debugfs.h

Source group: `group-004031-b2fce453845f`
Grouped report: `Docs/researches/groups/group-004031-b2fce453845f_research.md`

## `sources/bpf-next/net/bluetooth/hci_debugfs.h`
- Purpose: compile-time wrapper for the debugfs hooks used by the HCI core/connection code.
- Important symbols: declarations for `hci_debugfs_create_common`, `hci_debugfs_create_bredr`, `hci_debugfs_create_le`, `hci_debugfs_create_conn`, and `hci_debugfs_create_basic`; under `!CONFIG_BT_DEBUGFS`, each becomes an inline no-op.
- Dependencies: `CONFIG_BT_DEBUGFS` is the only real configuration input; this header exists to keep call sites free of local `#ifdef`s.
- Integration role: lets `hci_core.c` and `hci_conn.c` always call debugfs setup helpers without paying runtime checks when the feature is disabled.
- Risks: minimal. The main behavioral point is silent feature elision when debugfs support is off, so any debugging workflow that assumes these nodes exist must account for configuration.
- Study notes: this file is small but useful for understanding that debugfs support is optional and not part of the mandatory runtime interface.
