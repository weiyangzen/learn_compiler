# Research: sources/bpf-next/drivers/hid/bpf/progs/HP__Elite-Presenter.bpf.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/HP__Elite-Presenter.bpf.c`
Targeted report-descriptor fixup for the HP Elite Presenter over Bluetooth. It changes one byte at offset 79 from mouse collection usage `0x02` to pointer `0x01`, improving separation of the device’s multiple collections; `probe()` only checks descriptor length `264`. Integration role is a minimal HID-BPF replacement for a quirkier in-kernel fix. Risk/study point: the patch is intentionally byte-positional and assumes the legacy broken descriptor format remains unchanged.
