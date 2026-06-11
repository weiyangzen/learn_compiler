# Research: sources/bpf-next/sound/pci/asihpi/hpioctl.c

Source group: `group-004237-8299717f6dc6`
Grouped report: `Docs/researches/groups/group-004237-8299717f6dc6_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpioctl.c`
- Purpose: Linux ioctl bridge for HPI user space, plus PCI probe/remove and module init/exit for AudioScience adapters.
- Important symbols: module params `prealloc_stream_buf` and `hpi_debug_level`; global `adapters[HPI_MAX_ADAPTERS]`; `asihpi_hpi_ioctl()`, `asihpi_adapter_probe()`, `asihpi_adapter_remove()`, `asihpi_init()`, `asihpi_exit()`, and exported `hpi_send_recv()`.
- Dependencies/integration: uses `hpi_send_recv_ex()` for actual dispatch, `hpi_find_adapter()` from lower layers, Linux PCI APIs for BAR mapping and IRQ setup, and per-adapter mutex/buffer state from `struct hpi_adapter`.
- Risks: ioctl only special-cases embedded stream data pointers for `HPI_OSTREAM_WRITE` / `HPI_ISTREAM_READ`; other pointer-bearing messages depend on protocol discipline; probe error paths do not visibly send adapter-delete if create succeeded later fails; local `adapter` is copied into global state before mutex re-init, which is deliberate but subtle.
- Study notes: split the file mentally into two parts: user-space marshalling in `asihpi_hpi_ioctl()`, and hardware discovery/lifecycle in probe/remove.
