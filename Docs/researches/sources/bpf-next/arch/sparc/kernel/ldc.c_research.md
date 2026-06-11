# Research: sources/bpf-next/arch/sparc/kernel/ldc.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/ldc.c`
Purpose: Logical Domain Channel transport/link-layer driver for sun4v LDOM communication, including handshake, ring queues, reliable/unreliable/stream framing, IOMMU-style cookie mapping, and HV copy/map operations. Important symbols include `struct ldc_channel`, `struct ldc_packet`, handshake states (`LDC_HS_*`), mode ops (`raw_ops`, `nonraw_ops`, `stream_ops`), IRQ handlers `ldc_rx()`/`ldc_tx()`, and exported APIs such as `ldc_alloc()`, `ldc_bind()`, `ldc_connect()`, `ldc_read()`, `ldc_write()`, `ldc_map_*()`, `ldc_copy()`. Dependencies are sun4v hypervisor calls (`sun4v_ldc_*`), machine description init for `ldom_domaining_enabled`, Linux scatterlist/IOMMU helpers, and caller-supplied event callbacks. Integration role: core virtualization data plane for guest/LDOM services; manages queue registration with the hypervisor and protocol-state transitions up to `LDC_STATE_CONNECTED`. Risks/study notes: state is split across software queue pointers, HV queue state, and handshake state; error handling often collapses to `ldc_abort()`/`-ECONNRESET`, and the file itself documents missing global locking around `ldc_channel_list`.
