# Research: sources/bpf-next/drivers/usb/host/xhci-debugfs.c

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-debugfs.c`
- Purpose: builds debugfs visibility for xHCI registers, rings, contexts, ports, stream state, and root-port bandwidth data.
- Important symbols: `xhci_debugfs_regset()`, `xhci_debugfs_extcap_regset()`, ring/context show helpers, `xhci_debugfs_create_slot()`/`_endpoint()`/`_stream_files()`, and the writable port debugfs file that accepts `"compliance"`.
- Dependencies: debugfs/seq_file, xHCI TRB/context decode helpers, extended capability scanning, and PM-assisted bandwidth queries.
- Integration role: this is operator/diagnostic plumbing; it mirrors controller internal state into per-controller and per-device debugfs trees and follows slot/endpoint lifetime.
- Risks/study notes: some debugfs nodes mutate hardware state (`portsc` compliance write); private pointers must stay aligned with slot/endpoint teardown; protocol capability register dumping adjusts register count dynamically from PSI count.
