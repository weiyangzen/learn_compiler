# Research: sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_hw.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_hw.h`
- Purpose: declares gen3 region geometry, capability constants, and the public MMIO/virtual-channel helpers.
- Important symbols/configuration: PF/VF RDMA region offsets and lengths, push-page limits, inline data size, IRD/ORD caps, and `ig3rdma_get_reg_addr()` / `ig3rdma_vchnl_send_sync()`.
- Dependencies: shared by `ig3rdma_hw.c` and `ig3rdma_if.c`.
- Integration role: small hardware contract for IDPF-backed gen3 operation where register lookup is no longer a trivial BAR offset.
- Risks/study notes: `IG3_MAX_APFS`/`IG3_MAX_AVFS` feed function-count limits in `ig3rdma_init_hw()`. Region constants are critical because the probe path ioremaps based on them directly.
