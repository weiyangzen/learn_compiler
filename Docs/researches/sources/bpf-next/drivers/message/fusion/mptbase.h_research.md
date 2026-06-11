# Research: sources/bpf-next/drivers/message/fusion/mptbase.h

Source group: `group-002282-702d2dff452a`
Grouped report: `Docs/researches/groups/group-002282-702d2dff452a_research.md`

## `sources/bpf-next/drivers/message/fusion/mptbase.h`
- Core shared header for the Fusion MPT stack. It defines driver-wide limits, wire-format helpers, adapter/request/reply data structures, config-page support types, management-command state, and the callback/registration API used by protocol drivers (`mptctl`, `mptfc`, `mptlan`, SAS/SPI code).
- Important constants/configuration: queue depths (`MPT_*REQ/REPLY_DEPTH`), frame sizes (`MPT_MAX_FRAME_SIZE`, `MPT_REPLY_FRAME_SIZE`), scatter-gather depth tuning from Kconfig (`CONFIG_FUSION_MAX_SGE`, `CONFIG_FUSION_MAX_FC_SGE`), sense buffer sizing, bus/device limits, and SGE flag macros (`MPT_SGE_FLAGS_*`).
- Key symbols: `MPT_ADAPTER` is the central per-controller state object; `MPT_FRAME_HDR` overlays MPI request/reply/frame-tracker views; `MPT_MGMT` tracks synchronous management commands; `VirtTarget`/`VirtDevice` represent midlayer-visible targets/LUNs; `CONFIGPARMS` is the public config-page request wrapper; callback typedefs (`MPT_CALLBACK`, `MPT_EVHANDLER`, `MPT_RESETHANDLER`) define the plugin model.
- Dependencies are explicit and ABI-relevant: Linux PCI/SCSI/kernel types plus many `lsi/mpi*.h` firmware interface headers. The `SYSIF_REGS` layout hard-codes the device register block, so binary compatibility depends on the MPI register map.
- Integration role: every visible driver file includes this header, uses the exported registration functions (`mpt_register`, `mpt_event_register`, `mpt_config`, `mpt_get_msg_frame`, `mpt_put_msg_frame`, reset helpers), and stores driver-private runtime in `MPT_ADAPTER`.
- Risks/study notes: this header encodes many implicit invariants. `MPT_FRAME_TRACKER` deliberately aliases message-context fields and warns that free-list linkage destroys header contents on non-32-bit systems. Several limits are fixed-size and old-hardware-specific. Locking requirements for fields inside `MPT_ADAPTER` are mostly conventional rather than enforced by types. Endianness, DMA address width, and frame-size assumptions are spread through macros, so any consumer must respect the exact layout.
