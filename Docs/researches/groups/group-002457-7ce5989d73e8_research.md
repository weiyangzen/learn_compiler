## `sources/bpf-next/drivers/net/ethernet/freescale/gianfar.c`
Purpose: main Freescale Gianfar/TSEC/eTSEC Ethernet MAC driver implementation. It owns probe/remove, DT parsing, queue/group setup, PHY attach, DMA ring lifecycle, NAPI RX/TX processing, interrupt handling, feature toggles, reset/recovery, WoL suspend/resume, and hardware timestamp control.

Important symbols/configuration:
- Device bring-up/teardown: `gfar_probe()`, `gfar_of_init()`, `startup_gfar()`, `stop_gfar()`, `gfar_close()`, `gfar_remove()`.
- Hardware programming: `gfar_mac_reset()`, `gfar_hw_init()`, `gfar_init_tx_rx_base()`, `gfar_mac_rx_config()`, `gfar_mac_tx_config()`, `gfar_configure_coalescing()`, `gfar_init_filer_table()`.
- Queue/ring management: `gfar_alloc_tx_queues()`, `gfar_alloc_rx_queues()`, `gfar_alloc_skb_resources()`, `gfar_init_bds()`, `gfar_alloc_rx_buffs()`, `free_skb_resources()`.
- Data path: `gfar_start_xmit()`, `gfar_clean_tx_ring()`, `gfar_clean_rx_ring()`, `gfar_process_frame()`.
- Link/PHY: `init_phy()`, `adjust_link()`, `gfar_update_link_state()`, `gfar_configure_serdes()`, `gfar_get_interface()`.
- PM/WoL: `gfar_suspend()`, `gfar_resume()`, `gfar_restore()`, `gfar_filer_config_wol()`.
- DT/model flags drive capability bits such as `FSL_GIANFAR_DEV_HAS_*`; compatible `"fsl,etsec2"` selects multi-queue/multi-group mode.

Dependencies:
- Linux netdev/NAPI/PHY/ethtool infrastructure, OF/device-tree APIs, DMA mapping, workqueues, PM hooks, VLAN/checksum helpers, timestamping APIs.
- Register layout, bit definitions, queue/group structs, and helpers come from `gianfar.h`.
- `gfar_ethtool_ops` and `gfar_set_features()` are implemented in `gianfar_ethtool.c`.

Integration role:
- Bridges OF-described MAC hardware into a `net_device`.
- Maps hardware queue/group concepts to Linux TX/RX queues and NAPI instances.
- Uses feature bits to enable checksum offload, VLAN accel, RX filer, extended hash, RMON, multi-interrupt, PTP timestamping, and WoL.
- Exposes runtime behavior via `net_device_ops`, IRQ handlers, and PM callbacks.

Risks:
- Reset/stop/start paths are complex and stateful; many feature changes fully stop and rebuild rings.
- TX timestamp/checksum/VLAN FCB handling is subtle; errata workarounds can disable hardware checksum mid-path.
- RX page reuse logic depends on correct fragment sizing and page refcount assumptions.
- Multiple concurrency domains exist: NAPI, IRQ masking/unmasking, PHY callbacks, reset workqueue, and `GFAR_RESETTING`/`GFAR_DOWN` state bits.
- Error handling on partial DMA mapping/allocation failure is manual and easy to regress.

Study notes:
- Read this in lifecycle order: `gfar_probe()` -> `gfar_of_init()` -> `gfar_hw_init()` -> `gfar_enet_open()` -> `startup_gfar()`.
- Then follow fast paths: `gfar_start_xmit()`/`gfar_clean_tx_ring()` and `gfar_receive()` -> `gfar_poll_rx_sq()` -> `gfar_clean_rx_ring()`.
- Device variants matter: SQ/SG vs MQ/MG and TSEC vs eTSEC materially change IRQ layout, register usage, and feature exposure.

## `sources/bpf-next/drivers/net/ethernet/freescale/gianfar.h`
Purpose: hardware ABI/header for the driver. It defines register maps, descriptor/FCB layouts, bitfields, device capability flags, queue/group/private driver structures, and inline MMIO/ring helpers used by the `.c` files.

Important symbols/configuration:
- Hardware wire/register ABI: `struct gfar`, `struct rmon_mib`, `struct txbd8`, `struct rxbd8`, `struct txfcb`, `struct rxfcb`.
- Core sizing/constants: `MAX_TX_QS`, `MAX_RX_QS`, `MAXGROUPS`, `DEFAULT_{TX,RX}_RING_SIZE`, `GFAR_RXB_TRUESIZE`, `GFAR_JUMBO_FRAME_SIZE`.
- Register/descriptor bits: `MACCFG*`, `ECNTRL_*`, `RCTRL_*`, `TCTRL_*`, `IEVENT_*`, `IMASK_*`, `TXBD_*`, `RXBD_*`, filer `RQFCR_*`/`RQFPR_*`.
- Driver state/data: `struct gfar_private`, `struct gfar_priv_tx_q`, `struct gfar_priv_rx_q`, `struct gfar_priv_grp`, `struct gfar_extra_stats`, `struct rmon_overflow`.
- Inline helpers: `gfar_read()`, `gfar_write()`, `gfar_write_filer()`, `gfar_write_isrg()`, `gfar_wmb()`, `gfar_clear_txbd_status()`, `gfar_rxbd_unused()`, `gfar_rxbd_dma_lastfree()`.

Dependencies:
- Linux kernel networking, PHY, DMA/MMIO, workqueue, ethtool types.
- PowerPC-specific barrier optimization in `gfar_wmb()` via `eieio()` under `CONFIG_PPC`.

Integration role:
- Encodes the hardware/software contract for MMIO offsets and endian-safe accessors.
- Supplies the structural layout shared by core driver code and ethtool support.
- Defines feature flags and state bits that gate many runtime paths.

Risks:
- `struct gfar` is a packed MMIO register map by offset convention; any mismatch would corrupt register accesses.
- Descriptor status/length sharing through unions and big-endian access requires strict care.
- Ring-size macros assume power-of-two sizes; several algorithms rely on this invariant.
- `gfar_wmb()` intentionally uses a weaker PPC barrier than generic `wmb()`, so ordering assumptions are architecture-sensitive.

Study notes:
- Treat this as the driver’s ABI reference. Understanding `struct gfar_private` plus `struct gfar` offsets makes the `.c` control flow much easier to follow.
- The filer and hash-related constants are especially important for ethtool RX classification support.

## `sources/bpf-next/drivers/net/ethernet/freescale/gianfar_ethtool.c`
Purpose: ethtool-facing control plane for Gianfar. It exposes stats, register dumps, interrupt coalescing, ring sizing, pause settings, message level, WoL, RX flow steering/classifier programming, RX hash field programming, and timestamp capabilities.

Important symbols/configuration:
- Stats/regs: `gfar_gstrings()`, `gfar_fill_stats()`, `gfar_sset_count()`, `gfar_get_regs()`.
- Coalescing/rings: `gfar_gcoalesce()`, `gfar_scoalesce()`, `gfar_gringparam()`, `gfar_sringparam()`, with bounds `GFAR_MAX_COAL_USECS`/`GFAR_MAX_COAL_FRAMES`.
- Pause/features: `gfar_gpauseparam()`, `gfar_spauseparam()`, `gfar_set_features()`, message level getters/setters.
- WoL under `CONFIG_PM`: `gfar_get_wol()`, `gfar_set_wol()`.
- RX classification/filer pipeline: `gfar_set_nfc()`, `gfar_get_nfc()`, `gfar_add_cls()`, `gfar_del_cls()`, `gfar_process_filer_changes()`, `gfar_convert_to_filer()`, `gfar_write_filer_table()`, `gfar_set_rxfh_fields()`, `gfar_ethflow_to_filer_table()`.
- Timestamp capability exposure: `gfar_get_ts_info()` using `fsl,etsec-ptp`.

Dependencies:
- Depends heavily on `gianfar.h` structures/constants and on core driver helpers such as `stop_gfar()`, `startup_gfar()`, `gfar_mac_reset()`, `gfar_write_filer()`.
- Uses Linux ethtool/PHY APIs, VLAN helpers, OF platform lookup, and QorIQ PTP support.

Integration role:
- Supplies `gfar_ethtool_ops`, which `gfar_probe()` installs into `net_device`.
- Converts user-space ethtool requests into direct hardware register updates or full device restart/rebuilds.
- Maintains a software shadow/list of RX filer rules (`priv->rx_list`) and replays them into hardware.

Risks:
- Many setters take the device through reset-sensitive paths guarded only by `GFAR_RESETTING`; concurrent operations can still be delicate.
- Filer translation is dense and mask semantics are inverted for ethtool compatibility (`gfar_invert_masks()`), which is easy to misunderstand.
- Hardware rule-table space is tight; rule insertion can fail with `-EBUSY` depending on expansion/clustering.
- `gfar_get_ts_info()` depends on a separate PTP platform device lookup rather than direct binding.

Study notes:
- For operational knobs, start with `gfar_ethtool_ops`.
- For RX classifier behavior, follow `gfar_set_nfc()` -> `gfar_add_cls()` -> `gfar_process_filer_changes()` -> `gfar_convert_to_filer()` -> `gfar_write_filer_table()`.
- Coalescing and ring changes are not just bookkeeping; they trigger MAC reset or full stop/start depending on interface state.
