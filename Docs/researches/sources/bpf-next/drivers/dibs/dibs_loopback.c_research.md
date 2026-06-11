# Research: sources/bpf-next/drivers/dibs/dibs_loopback.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dibs/dibs_loopback.c`
- Purpose: implements a software loopback DIBS device that allocates local buffers, exposes DIBS ops, and simulates data movement/interrupt delivery.
- Key symbols/config: global `lo_dev`; `dibs_lo_ops`; `DIBS_LO_SUPPORT_NOCOPY`; `DIBS_LO_MAX_DMBS`; hash table of `dibs_lo_dmb_node` keyed by random `token`; `dmb_clientid_arr` ties DMB slots to client IDs.
- Dependencies/integration: depends on `dibs_dev_alloc/add/del`, `struct dibs_dev_ops`, UUID helpers, folio allocation, kernel hash tables, and client callback `subs[client_id]->ops->handle_irq()`. `dibs_loopback_init/exit()` are called by `dibs_main.c`.
- Risks/study notes: token uniqueness is handled by retry under write lock; DMB lifetime uses `refcount_t` plus hash lookup under `rwlock_t`. `move_data()` copies under the hash read lock, then optionally synthesizes an IRQ mask with `ror16(0x1000, idx)`. Study the unregister/attach/detach paths closely: there is a deliberate race-handling branch where attach can fail if unregistration has decremented refcount to zero but hash removal has not finished yet.
