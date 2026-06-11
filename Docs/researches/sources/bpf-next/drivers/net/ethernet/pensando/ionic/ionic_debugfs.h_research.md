# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_debugfs.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_debugfs.h`
Purpose: declaration and stub header for ionic debugfs support.

Important symbols/configuration: full function declarations under `CONFIG_DEBUG_FS`, and no-op inline stubs otherwise.

Dependencies: debugfs core and forward declarations for `struct ionic`, `ionic_lif`, `ionic_qcq`.

Integration role: lets the rest of the driver call debugfs hooks unconditionally without preprocessor clutter.

Risks: none visible; standard kernel pattern.

Study notes: the stubbed interface is important for reading call sites, because debugfs operations disappear entirely in non-debug builds.
