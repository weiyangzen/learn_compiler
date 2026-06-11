# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/xsk.h

Source group: `group-002513-6677f7d11ece`
Grouped report: `Docs/researches/groups/group-002513-6677f7d11ece_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/xsk.h`
- Purpose: public interface for the `idpf` XSK/AF_XDP support layer.
- Important symbols: queue setup/clear (`idpf_xsk_setup_queue`, `idpf_xsk_clear_queue`), wakeup init (`idpf_xsk_init_wakeup`), buffer queue lifecycle (`idpf_xskfq_init`, `idpf_xskfq_rel`), TX cleanup/transmit (`idpf_xsksq_clean`, `idpf_xsk_xmit`), RX poll (`idpf_xskrq_poll`), pool setup/wakeup entry points.
- Dependencies: forward declarations keep the header narrow; consumers need `enum virtchnl2_queue_type`, `struct netdev_bpf`, and core `idpf` queue/vport types.
- Integration role: boundary between generic `idpf` code and the XSK-specific implementation in `xsk.c`.
- Risks/study notes: the header exposes only operational entry points, so most invariants live in `xsk.c`; review callers to see when queues are expected to be XSK-capable.
