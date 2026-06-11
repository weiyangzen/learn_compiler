# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_main.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_main.c`
- Purpose: VF PCI driver, queue/software resource allocation, MSI-X setup, PF handshake, queue programming, and algorithm registration.
- Important symbols/config: worker/tasklet scaffolding, `alloc/init/cleanup_*_queues`, register writers like `cptvf_write_vq_*`, misc/done interrupt handlers, `cptvf_device_init`, and the VF `probe/remove/shutdown`.
- Dependencies/integration/risk: integrates mailbox, request manager, and algorithms. Risks: `free_pending_queues()` returns after freeing the first queue, which is harmless with `CPT_NUM_QS_PER_VF == 1` but wrong for scaling; `remove()` only performs full cleanup if PF acknowledges `VF_DOWN`; and several error paths free the misc IRQ but not all resources allocated later.
