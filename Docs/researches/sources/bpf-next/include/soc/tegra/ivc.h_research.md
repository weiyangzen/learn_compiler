# Research: sources/bpf-next/include/soc/tegra/ivc.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/ivc.h`
This is the public API for Tegra IVC shared-memory channels. The main state is `struct tegra_ivc`, which tracks RX/TX `iosys_map`s, DMA physical addresses, frame geometry, and an optional notification callback; the main operations are read/write frame acquisition/advance, `tegra_ivc_notified()`, `tegra_ivc_reset()`, sizing helpers, and `tegra_ivc_init()/cleanup()`. It depends on device, DMA, and `iosys_map`, and it integrates directly under BPMP transport and any other Tegra firmware shared-memory IPC users. Risks/study notes: correct queue use is handshake-sensitive, `tegra_ivc_notified()` explicitly models reset-in-progress with `-EAGAIN`, and callers must respect frame sizing/alignment rules rather than treating the channel as a byte stream.
