# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/hif.h

Source group: `group-002750-4ed49cbbe3e3`
Grouped report: `Docs/researches/groups/group-002750-4ed49cbbe3e3_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/hif.h`
- Purpose: HIF protocol/configuration header defining request modes, mailbox address map, scatter request structures, IRQ register layouts, and the HIF backend ops table.
- Important symbols/configuration: request bitfields (`HIF_READ/WRITE`, sync/async, byte/block, fixed/incremental), precomposed request macros (`HIF_WR_ASYNC_BLOCK_INC`, etc.), mailbox/GMBOX constants, scatter limits, communication timeout, `struct ath6kl_hif_ops`.
- ABI/binary-tooling-relevant structs: packed register blocks `ath6kl_irq_proc_registers` and `ath6kl_irq_enable_reg`; `hif_scatter_req` with flexible array `scat_list[]`; `bus_request` queue element.
- Dependencies: includes `common.h`, `core.h`, and Linux scatterlist support.
- Integration role: defines the contract transport backends must satisfy and the exact flag vocabulary used by generic HIF/HTC code when issuing reads, writes, BMI accesses, suspend/resume, and pipe operations.
- Risks: many constants are hardware-address/layout sensitive; packed register structs and request-flag combinations must match device expectations exactly; scatter request lifetime is split across HIF and HTC layers.
- Study notes: this file is the authoritative description of ath6kl’s low-level bus transaction model. The request macro combinations are used everywhere else and are worth memorizing.
