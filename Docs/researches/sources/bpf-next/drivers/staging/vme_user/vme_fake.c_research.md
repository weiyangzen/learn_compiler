# Research: sources/bpf-next/drivers/staging/vme_user/vme_fake.c

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/staging/vme_user/vme_fake.c`
- Software-only bridge implementation for testing the VME framework without hardware: emulates master/slave windows, interrupts, CR/CSR backing memory, and location monitors entirely in RAM.
- Important symbols/config: fixed capacities `FAKE_MAX_MASTER`/`FAKE_MAX_SLAVE`; `struct fake_driver` holds emulated register state; `fake_master_read/write()` and `fake_vmeread*/fake_vmewrite*()` emulate transfer-width behavior; `fake_irq_generate()` uses a tasklet to route back into `vme_irq_handler()`.
- Dependencies/integration: plugs into the generic framework by filling `struct vme_bridge` ops and registering a synthetic root device/bridge. Risks/study notes: this driver does not initialize DMA resource lists or error-handler lists via `vme_init_bridge()`, so generic DMA/error paths look unsafe here; `fake_master_rmw()` uses logical `&&` where bitwise masking is expected, so RMW semantics look wrong; monitor index bounds are unchecked in LM attach/detach, and teardown does not obviously free the LM resource or kill the tasklet.
