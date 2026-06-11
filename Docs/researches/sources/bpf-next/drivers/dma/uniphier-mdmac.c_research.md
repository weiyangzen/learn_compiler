# Research: sources/bpf-next/drivers/dma/uniphier-mdmac.c

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/uniphier-mdmac.c`
DMAengine slave-only driver for UniPhier MIO DMAC using `virt-dma`, one SG element per hardware transaction, per-channel shared IRQs, and device-tree registration.

- Purpose: provides private memory-to-device and device-to-memory channels for the UniPhier MIO DMAC.
- Important symbols/configuration: `struct uniphier_mdmac_desc`, `struct uniphier_mdmac_chan`, `struct uniphier_mdmac_device`; channel register offsets under `UNIPHIER_MDMAC_CH_OFFSET/STRIDE`; `UNIPHIER_MDMAC_SLAVE_BUSWIDTHS`.
- Execution model: `uniphier_mdmac_prep_slave_sg()` stores caller SG metadata in a virtual descriptor; `uniphier_mdmac_handle()` programs exactly one SG chunk into registers, enables DONE IRQ, and starts the selected channel via the global `CMD` register.
- Completion path: ISR reads `IRQ_DET`, clears latched bits via `IRQ_REQ`, advances `sg_cur`, completes the virtual descriptor when all segments are done, then immediately starts the next segment or next queued descriptor.
- Dependencies/integration: layered on `virt-dma` (`vchan_tx_prep`, `vchan_issue_pending`, `vchan_cookie_complete`, `vchan_synchronize`), platform clock API, and OF DMA controller registration with `of_dma_xlate_by_chan_id`.
- Risks: device address registers are written as `0` in slave mode, so the real peripheral-side address must be implied by hardware wiring rather than per-transfer config; abort completion is inferred by `mc->md == NULL`, because DONE also fires on abort; residue is segment-granular, not byte-perfect across in-flight SG transitions.
- Study notes: there is no `device_config` hook, which reinforces that addressing is fixed by hardware/channel identity; unlike `uniphier-xdmac`, this block is not general-purpose memcpy-capable.
