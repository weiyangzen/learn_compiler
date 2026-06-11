## `sources/bpf-next/drivers/staging/vme_user/vme.c`
- Core VME bus/framework implementation: owns bus registration (`vme_bus_type`, `vme_register_bridge`, `vme_register_driver`), generic resource lifecycle for master/slave/DMA/location-monitor objects, and exported helper API that backend bridge drivers plug into.
- Important symbols: `find_bridge()` resolves a generic `vme_resource` back to its parent `vme_bridge`; `vme_*_request/set/get/free` wrap backend ops from `struct vme_bridge`; `vme_check_window()` validates address-space bounds; `vme_irq_*` and error-handler registration provide shared interrupt/error plumbing; `vme_master_mmap_prepare()` exposes master windows through `mmap_action_simple_ioremap`.
- Dependencies/integration: depends on `vme.h` public API and `vme_bridge.h` backend contract; bridge drivers such as `vme_fake.c` and `vme_tsi148.c` populate resource lists and function pointers consumed here; user-facing code (`vme_user.c`) calls these exports. Risks/study notes: many paths dereference `bridge` after `find_bridge()` without guarding invalid `resource`; `statid` is not range-checked in `vme_irq_request/free/handler`, so callback array indexing can go out of bounds; error-handler and bus lists rely on coarse external locking, so concurrency assumptions are worth tracing before changes.

## `sources/bpf-next/drivers/staging/vme_user/vme.h`
- Public VME framework header: defines capability bitmasks, public driver/device/resource structs, and the exported function surface for resource management, DMA, IRQs, location monitors, and bus/slot queries.
- Important symbols/config: address-space flags (`VME_A16`..`VME_USER4`), cycle flags (`VME_SCT`..`VME_DATA`), data widths (`VME_D8`..`VME_D64`), DMA route/pattern flags, `struct vme_resource`, `struct vme_dev`, and `struct vme_driver`. `VME_NUM_STATUSID` fixes interrupt vector space at 256, and `VME_MAX_BRIDGES` is tied to the width of `unsigned int`.
- Dependencies/integration: included by the core, bridge drivers, and the user driver. Risks/study notes: the API is intentionally bitmask-heavy, so callers must request subsets that match bridge capability masks exactly; `VME_A64_MAX` is written as `0x10000000000000000ULL`, which is not representable in 64 bits and is only safely handled because `vme_check_window()` special-cases A64 instead of comparing against the macro.

## `sources/bpf-next/drivers/staging/vme_user/vme_bridge.h`
- Backend-facing bridge contract: defines per-resource internal structs, the master `struct vme_bridge`, and the function-pointer ABI that hardware-specific drivers must implement.
- Important symbols/config: `struct vme_master_resource`, `vme_slave_resource`, `vme_dma_resource`, `vme_lm_resource`, `vme_error_handler`, `vme_irq`, and the bridge ops table (`master_*`, `slave_*`, DMA list ops, IRQ ops, LM ops, slot_get, alloc/free_consistent). `VME_CRCSR_BUF_SIZE` fixes the CR/CSR shadow size at 508 KiB.
- Dependencies/integration: the generic core in `vme.c` walks these lists and dispatches through these callbacks; `vme_fake.c` and `vme_tsi148.c` instantiate/populate this structure. Risks/study notes: lock choice is part of the contract (`spinlock_t` for master windows, `mutex` elsewhere), so backend ops must respect sleep/non-sleep context; this header carries ABI-relevant layout for DMA attributes and error handling, so list ownership and callback lifetime need close review.

## `sources/bpf-next/drivers/staging/vme_user/vme_fake.c`
- Software-only bridge implementation for testing the VME framework without hardware: emulates master/slave windows, interrupts, CR/CSR backing memory, and location monitors entirely in RAM.
- Important symbols/config: fixed capacities `FAKE_MAX_MASTER`/`FAKE_MAX_SLAVE`; `struct fake_driver` holds emulated register state; `fake_master_read/write()` and `fake_vmeread*/fake_vmewrite*()` emulate transfer-width behavior; `fake_irq_generate()` uses a tasklet to route back into `vme_irq_handler()`.
- Dependencies/integration: plugs into the generic framework by filling `struct vme_bridge` ops and registering a synthetic root device/bridge. Risks/study notes: this driver does not initialize DMA resource lists or error-handler lists via `vme_init_bridge()`, so generic DMA/error paths look unsafe here; `fake_master_rmw()` uses logical `&&` where bitwise masking is expected, so RMW semantics look wrong; monitor index bounds are unchecked in LM attach/detach, and teardown does not obviously free the LM resource or kill the tasklet.

## `sources/bpf-next/drivers/staging/vme_user/vme_tsi148.c`
- Real PCI bridge driver for the Tundra/Tempe TSI148: handles PCI probe/remove, register programming, master/slave window setup, DMA linked lists, location monitors, CR/CSR setup, and IRQ/error dispatch.
- Important symbols/config: `tsi148_probe/remove`, `tsi148_irqhandler` plus subhandlers, `tsi148_master_set/get/read/write/rmw`, `tsi148_slave_set/get`, DMA helpers (`tsi148_dma_list_add/exec/empty`), LM helpers, `err_chk` and `geoid` module params. The code translates generic VME flags into register fields defined in `vme_tsi148.h`.
- Dependencies/integration: depends on PCI, MMIO, DMA APIs, `vme.c` exports, and the register/descriptor definitions in `vme_tsi148.h`; it populates a `vme_bridge` consumed by the generic framework and by `vme_user.c`. Risks/study notes: `tsi148_master_set()` takes `image->lock` and then calls resource-allocation code that may sleep, which is a serious locking smell; error-check mode allocates and uses a reserved `flush_image`, but cleanup paths do not obviously free that extra master resource; `tsi148_lm_get()` ORs into caller-provided outputs without clearing them first, so callers relying on zero-init matter.

## `sources/bpf-next/drivers/staging/vme_user/vme_tsi148.h`
- Hardware definition header for the TSI148: declares the per-device private struct, DMA descriptor layout, register offsets, register-group arrays, and the large set of bitfield macros used by `vme_tsi148.c`.
- Important symbols/config: `struct tsi148_driver`, `struct tsi148_dma_descriptor`, `struct tsi148_dma_entry`; array constants like `TSI148_LCSR_OT[]`, `TSI148_LCSR_IT[]`, `TSI148_LCSR_DMA[]`, `TSI148_LCSR_VICR_IRQL[]`; and the full outbound/inbound/DMA/IRQ/CRCSR register map.
- Dependencies/integration: consumed directly by `vme_tsi148.c`; also depends on `vme_bridge.h` types for `flush_image`. Risks/study notes: this file is effectively the driver’s hardware ABI description, so descriptor layout, endian annotations (`__be32`), and offset arrays are the parts to audit first when debugging DMA or MMIO misprogramming.

## `sources/bpf-next/drivers/staging/vme_user/vme_user.c`
- User-space access driver that exposes one selected VME bridge as `/dev/bus/vme/*` character devices, preserving a legacy-style interface for 4 master windows, 4 slave windows, and one control node.
- Important symbols/config: `struct image_desc` tracks per-node buffers/resources/mmap refs; `vme_user_fops` wires read/write/llseek/ioctl/mmap; `VME_MAJOR` is fixed at 221; slave windows get coherent buffers via `vme_alloc_consistent()`, masters use kernel bounce buffers; `VME_IRQ_GEN`, `VME_GET/SET_MASTER`, and `VME_GET/SET_SLAVE` are the supported ioctls.
- Dependencies/integration: depends on the generic VME API from `vme.h` and ABI structs from `vme_user.h`; registers as a `vme_driver` and binds through `vme_bus_type`. Risks/study notes: the driver is intentionally single-device (`vme_user_bridge` global) and `VME_USER_BUS_MAX` is 1; `vme_user_match()` compares `vme_slot_num(vdev)` against `vdev->num`, which looks like slot-vs-enumeration conflation; mmap reference counting is local to masters and blocks reconfiguration, so any crashy path around `mmap_count` deserves attention.

## `sources/bpf-next/drivers/staging/vme_user/vme_user.h`
- User/kernel ABI header for the `vme_user` character driver.
- Important symbols/config: `struct vme_master`, `struct vme_slave`, `struct vme_irq_id`, `VME_IOC_MAGIC`, ioctl numbers `VME_GET_SLAVE`, `VME_SET_SLAVE`, `VME_GET_MASTER`, `VME_SET_MASTER`, `VME_IRQ_GEN`, and `VME_USER_BUS_MAX`.
- Dependencies/integration: shared by `vme_user.c`; the fixed-width `__packed` structs are the ABI surface userspace must match exactly. Risks/study notes: the ABI directly exposes low-level bus attributes (`aspace`, `cycle`, `dwidth`) and has no versioning layer, so compatibility changes are expensive.

## `sources/bpf-next/drivers/target/Kconfig`
- Top-level Kconfig entry for the target-core subsystem: enables `TARGET_CORE` and the major backend plugins (`IBLOCK`, `FILEIO`, `PSCSI`, `USER2`), then includes fabric-specific submenus.
- Important symbols/config: `TARGET_CORE` depends on `BLOCK` and selects `CONFIGFS_FS`, `CRC_T10DIF`, `SCSI_COMMON`, `SGL_ALLOC`; backend symbols gate block, file, SCSI passthrough, and userspace target implementations. `TCM_USER2` is explicitly the supported userspace ABI version.
- Dependencies/integration: feeds the `drivers/target/Makefile` object selection and sources deeper Kconfig trees for loopback, FC, iSCSI, SBP, and remote target support. Study notes: this file is the configuration root for the whole target stack, so symbol dependencies here explain why later Makefiles compile or skip modules.

## `sources/bpf-next/drivers/target/Makefile`
- Build manifest for the generic SCSI target subsystem and its fabric/backend modules.
- Important symbols/config: `target_core_mod-y` lists the composite objects for `target_core_mod.o`; `obj-$(CONFIG_TARGET_CORE)` and `obj-$(CONFIG_TCM_*)` bind Kconfig symbols to modules; fabric directories are added conditionally.
- Dependencies/integration: tightly paired with `drivers/target/Kconfig`; the subordinate `source` entries there match the subdirectory `obj-*` lines here. Study notes: object ordering shows the core layering: configfs/device/fabric/HBA/transport/SPC/SBC/ALUA/stat/xcopy support all land in the base module.

## `sources/bpf-next/drivers/target/iscsi/Kconfig`
- Kconfig entry for the in-kernel iSCSI target fabric.
- Important symbols/config: `ISCSI_TARGET` depends on `INET` and selects `CRC32`, `CRYPTO`, and `CRYPTO_HASH`; it also sources the Chelsio offload sub-Kconfig.
- Dependencies/integration: gates `drivers/target/iscsi/Makefile` and enables the cxgbit offload option underneath. Study notes: the help text describes the iSCSI target as part of the broader SCSI target stack configured through configfs, so this is a fabric module, not the core target layer.

## `sources/bpf-next/drivers/target/iscsi/Makefile`
- Build manifest for the software iSCSI target module and optional cxgbit offload subdirectory.
- Important symbols/config: `iscsi_target_mod-y` aggregates protocol/auth/login/ERL/device/TPG/util/configfs/stat/transport sources into `iscsi_target_mod.o`; `obj-$(CONFIG_ISCSI_TARGET_CXGB4)` adds `cxgbit/`.
- Dependencies/integration: driven by `ISCSI_TARGET` and `ISCSI_TARGET_CXGB4` from Kconfig. Study notes: the object list reflects protocol layering, so it is a useful roadmap when tracing login, parameter negotiation, or transport behavior.

## `sources/bpf-next/drivers/target/iscsi/cxgbit/Kconfig`
- Kconfig switch for Chelsio T4/T5/T6 iSCSI target offload support.
- Important symbols/config: `ISCSI_TARGET_CXGB4` depends on `ISCSI_TARGET`, `CHELSIO_T4`, and `INET`, and selects `CHELSIO_LIB`; built module name is `cxgbit`.
- Dependencies/integration: nests under the iSCSI target Kconfig and gates the cxgbit Makefile/submodule. Study notes: the dependency on Chelsio’s NIC driver stack signals that this code is not standalone fabric logic; it is an offload ULD.

## `sources/bpf-next/drivers/target/iscsi/cxgbit/Makefile`
- Build manifest for the Chelsio iSCSI target offload driver.
- Important symbols/config: adds include paths into Chelsio `cxgb4`, `libcxgb`, and local iSCSI target headers; builds `cxgbit.o` from `cxgbit_main.o`, `cxgbit_cm.o`, `cxgbit_target.o`, and `cxgbit_ddp.o`.
- Dependencies/integration: compile-time coupled to both Chelsio Ethernet driver internals and the iSCSI target stack. Study notes: the extra include paths are a maintenance signal that this module consumes non-generic driver-private interfaces.

## `sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit.h`
- Private header for the cxgbit offload driver: defines core device/socket/listener state, skb control-block overlays, command/DDP metadata, and function prototypes shared across the cxgbit implementation files.
- Important symbols/config: `struct cxgbit_device`, `cxgbit_np`, `cxgbit_sock`, `cxgbit_cmd`, `cxgbit_iso_info`; state/flag enums for device and connection lifecycle; `union cxgbit_skb_cb` overlays `skb->cb`; inline refcount helpers and WR queue helpers (`cxgbit_sock_enqueue_wr`, `cxgbit_sock_dequeue_wr`); `cxgbit_cplhandlers[NUM_CPL_CMDS]` is the CPL dispatch table.
- Dependencies/integration: pulls in Linux net/core APIs, target iSCSI headers, and multiple Chelsio private headers (`t4_*`, `cxgb4_*`, `l2t`, `libcxgb_ppm`, `cxgbit_lro.h`); used by the cxgbit object files declared in the local Makefile. Risks/study notes: skb CB overlay usage is fragile and assumes exclusive ownership of `skb->cb`; the WR queue helpers take skb refs (`skb_get`) and rely on matching release paths elsewhere; `cdev2ppm()` dereferences an indirect firmware/PPM pointer, so DDP/offload debugging likely starts here.
