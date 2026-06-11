# Research: sources/bpf-next/drivers/infiniband/sw/siw/Kconfig

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/Kconfig`
- Purpose: Kernel config entry for the software iWARP (`siw`) driver.
- Important symbols/configuration: `config RDMA_SIW` is `tristate`, depends on `INET`, `INFINIBAND`, and `INFINIBAND_VIRT_DMA`, and selects `CRC32` and `NET_CRC32C`.
- Dependencies/config: Help text states SIW implements RDMA over TCP/IP and exposes both kernel and userspace verbs APIs, with user support via `libsiw`.
- Integration role: Build-time enablement for the alternate software RDMA transport in `drivers/infiniband/sw/siw`.
- Risks/study notes: No code here, but the dependency profile shows SIW is TCP/iWARP-oriented rather than UDP/RoCE like RXE.
