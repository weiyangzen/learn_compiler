# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/xdp.c

Source group: `group-002512-5974e1041793`
Grouped report: `Docs/researches/groups/group-002512-5974e1041793_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/xdp.c`
- Purpose: XDP integration for IDPF split-queue mode, including RX queue registration, XDP program propagation, XDP TX queue setup/teardown, completion polling, metadata exposure, and `ndo_bpf`/`ndo_xdp_xmit` entry points.
- Important symbols: `idpf_rxq_for_each()` abstracts iteration over RX queues across single/split models; `idpf_xdp_rxq_info_init[_all]()` registers `xdp_rxq_info` and memory models; `idpf_xdpsqs_get()` / `idpf_xdpsqs_put()` repurpose a subset of TX queues as dedicated XDP SQs; `idpf_xdpsq_poll()` and `idpf_xdpsq_complete()` reclaim XDP TX completions; `idpf_xdp()` handles `XDP_SETUP_PROG` and `XDP_SETUP_XSK_POOL`.
- Dependencies: `libeth` XDP helpers/macros define much of the queue/timer/send machinery; `xsk.h` supplies AF_XDP pool setup; `idpf_ptp.h` is used for RX hardware timestamp extension; and queue-model checks come from the driver core. This file assumes split TX queues for XDP and enables richer RX metadata only for split RX queues.
- Integration role: bridges driver queue objects to generic XDP infrastructure. RX registration binds queues to netdev/NAPI/page-pool or XSK memory; TX setup disables normal flow scheduling on XDP SQs, binds them to completion queues, and uses `libeth_xdpsq` timers for deferred cleanup.
- Metadata path: `idpf_xdpmo_rx_hash()` derives RSS hash type using RX ptype lookup tables; `idpf_xdpmo_rx_timestamp()` exposes RX timestamps only when the queue has PTP enabled and the descriptor timestamp-valid bit is set. `idpf_xdp_set_features()` advertises these metadata ops to the netdev for split RX queues.
- Program lifecycle: `idpf_xdp_setup_prog()` either swaps programs in-place when teardown/reset state makes that safe, or persists the requested program in `vport_config->user_config` and triggers a soft reset to reconfigure queue topology. It explicitly refuses XDP enablement when no TX queues can be spared.
- Risks: XDP support is intentionally limited to splitq TX mode; other combinations return `-EOPNOTSUPP`. There is subtle concurrency around `rcu_replace_pointer()` of per-RXQ programs, queue teardown, and soft reset. The XDP TX completion parser is tightly coupled to completion descriptor encoding and generation bits, so descriptor ABI drift would be severe.
- Study notes: read this file alongside `xdp.h` and the splitq descriptor definition in `virtchnl2_lan_desc.h`. The control-plane dependency is indirect but important: XDP queue availability and queue IDs/registers come from the virtchnl configuration established elsewhere.
