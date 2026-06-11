# Research: sources/bpf-next/drivers/crypto/tegra/tegra-se-main.c

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/tegra/tegra-se-main.c`
- Purpose: Tegra SE core transport/runtime driver. It binds platform + host1x pieces, owns command buffer BOs, submits host1x jobs, starts the crypto engine, and selects the AES or hash algorithm set from DT match data.
- Important symbols:
  - BO lifecycle: `tegra_se_cmdbuf_*()`, `tegra_se_host1x_bo_alloc()`.
  - Submission path: `tegra_se_host1x_submit()`.
  - Client lifecycle: `tegra_se_client_init()`, `tegra_se_client_deinit()`, `tegra_se_host1x_register()`.
  - Platform lifecycle: `tegra_se_probe()`, `tegra_se_remove()`.
  - HW descriptors: `tegra234_aes_hw`, `tegra234_hash_hw`, `tegra_se_of_match[]`.
- Dependencies: host1x client/channel/syncpt/job APIs, DMA mapping, crypto engine, clock enablement, IOMMU stream ID retrieval, and per-algorithm init/deinit callbacks from the other Tegra files.
- Integration role: this is the only place that knows how to translate an SE command buffer into a host1x job and how to instantiate the AES-vs-hash device personalities.
- Risks visible here:
  - `tegra_se_host1x_submit()` returns directly on syncpoint wait timeout without the normal `host1x_job_unpin()` / `host1x_job_put()` cleanup path.
  - `tegra_se_client_deinit()` drops `cmdbuf` but not `keybuf`, which looks like a lifetime leak.
  - `tegra_se_host1x_bo_alloc()` leaks the wrapper struct if `dma_alloc_attrs()` fails.
- Study notes:
  - `tegra_se_hw` is the pivot abstraction: register layout, host1x class, and algorithm init/deinit are all selected from DT match data.
  - The command buffers are generic host1x BOs wrapping coherent DMA memory, not ad hoc MMIO writes.
