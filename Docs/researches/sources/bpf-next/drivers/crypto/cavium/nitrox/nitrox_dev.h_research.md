# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_dev.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_dev.h`
- Purpose: core NITROX device model, queue model, SR-IOV state, stats, hardware info, and raw CSR helpers.
- Important symbols/config: `struct nitrox_cmdq`, `nitrox_hw`, `nitrox_q_vector`, `nitrox_vfdev`, `nitrox_iov`, `nitrox_device`, and helpers `nitrox_{read,write}_csr`, `nitrox_ready`, `nitrox_vfdev_ready`.
- Dependencies/integration/risk: this is the central shared type header for the whole NITROX subtree. Study queue fields like `response_head`, `backlog_head`, and `dbell_csr_addr/compl_cnt_csr_addr` before reading request or ISR code.
