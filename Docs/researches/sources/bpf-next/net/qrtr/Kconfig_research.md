# Research: sources/bpf-next/net/qrtr/Kconfig

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/qrtr/Kconfig`
- Purpose: build-time feature switches for Qualcomm IPC Router core and its transports.
- Important symbols/configuration: `CONFIG_QRTR` enables the core; `CONFIG_QRTR_SMD`, `CONFIG_QRTR_TUN`, and `CONFIG_QRTR_MHI` add RPMSG/SMD, userspace tunnel, and MHI transports respectively.
- Dependencies: SMD transport depends on `RPMSG` or `COMPILE_TEST`; MHI transport depends on `MHI_BUS`.
- Integration role: gates which QRTR transport objects get built and linked into the networking stack.
- Risks and study notes: no defaults are forced, so runtime availability depends entirely on Kconfig selection; `QRTR_TUN` is the only userspace endpoint bridge in this subset.
