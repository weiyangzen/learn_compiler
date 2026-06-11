# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/client.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/client.h`
Purpose: client-side constants, `struct ishtp_cl` definition, TX ring entry type, and public/internal APIs for client, ring, DMA, and request-block operations. Important configuration: default/max ring sizes, DMA slot size/threshold, and transfer-path constants `CL_TX_PATH_{DEFAULT,IPC,DMA}`.

Dependencies/integration: includes `ishtp-dev.h` and exposes the state carried across `client.c`, `hbm.c`, and DMA helpers. Risks/study notes: this struct is concurrency-heavy and mixes transport state, statistics, and lifetime ownership; understanding which fields are protected by which spinlock is essential because the header itself does not annotate locking rules.
