## `sources/bpf-next/drivers/bluetooth/hci_nokia.c`
- Purpose: serdev-based HCI UART driver for Nokia H4+ transport, including Nokia-specific negotiation/alive/radio packet handling, GPIO-controlled reset/wakeup, runtime PM, and firmware download for BCM2048/TI1271 parts.
- Important symbols/config: `struct nokia_bt_dev`; packet structs `hci_nokia_neg_*` and `hci_nokia_alive_*`; `nokia_setup()` state machine (`nokia_reset` -> `nokia_send_negotiation` -> `nokia_send_alive_packet` -> `nokia_setup_fw`); `nokia_recv_pkts[]`; OF match `"nokia,h4p-bluetooth"`; runtime PM hooks toggle UART flow control.
- Dependencies/integration: plugs into `hci_uart` via `nokia_proto`; uses serdev, GPIO, clock, firmware loader, Bluetooth H4 reassembly, and Broadcom helper `btbcm_set_bdaddr`; receives vendor packets through `h4_recv_buf()` and forwards normal HCI traffic to the core.
- Risks/study notes: setup is timing-sensitive (`CTS`, baud changes, completion timeouts, word alignment); firmware parser only actively executes `HCI_COMMAND_PKT` records and silently skips Nokia packet types; power-state booleans (`tx_enabled`, `rx_enabled`, `initialized`) are central to correct PM/wakeup behavior.

## `sources/bpf-next/drivers/bluetooth/hci_qca.c`
- Purpose: Qualcomm HCI UART driver with HCI_IBS in-band sleep, power sequencing, firmware/rampatch setup, crash-triggered memdump collection, serdev integration, and SoC-specific bring-up paths.
- Important symbols/config: `struct qca_data` tracks IBS states, timers, workqueue, memdump state, counters, and flags; `struct qca_serdev` holds GPIO/clock/power/firmware data; `qca_setup()` is the main init flow; `qca_recv_pkts[]` adds IBS packets on top of H4; OF/ACPI tables bind many QCA/WCN variants; `qca_device_data` tables encode regulator loads and capability quirks.
- Dependencies/integration: uses `hci_uart` protocol hooks, serdev, pwrseq/regulator/clk/gpio APIs, devcoredump, and helper APIs declared in `btqca.h`; allocates HCI quirks and callbacks (`hw_error`, `reset`, `wakeup`, BDADDR setter, HFP offload hooks) onto `hdev`.
- Risks/study notes: this file is largely a concurrency/state-machine driver; correctness depends on lock ordering, timer/workqueue interplay, and flag transitions around suspend/SSR/memdump; baudrate switching has SoC-specific timing and event-drop handling; error paths are complex and retry-heavy, so setup/power-off symmetry is worth tracing carefully.

## `sources/bpf-next/drivers/bluetooth/hci_serdev.c`
- Purpose: shared serdev transport glue for HCI UART protocols, bridging `serdev_device` callbacks and the generic Bluetooth `hci_dev` lifecycle.
- Important symbols/config: `hci_uart_write_work()` drains protocol TX queues into `serdev_device_write_buf`; `hci_uart_register_device_priv()` allocates/registers `hci_dev`; `hci_uart_open/close/flush/send_frame/setup()` are the HCI-facing methods; `hci_serdev_client_ops` wires RX/TX wakeups from serdev.
- Dependencies/integration: all serdev Bluetooth UART protocols (`QCA`, `Nokia`, etc.) register through this layer using `struct hci_uart_proto`; it relies on protocol-supplied `open/close/setup/recv/enqueue/dequeue`.
- Risks/study notes: partial-write handling is done via `hu->tx_skb`; `HCI_QUIRK_NON_PERSISTENT_SETUP` changes port-open semantics materially; `hci_uart_setup()` may set init/oper baudrates before vendor `setup()`, so protocol-specific expectations must match this sequencing.

## `sources/bpf-next/drivers/bluetooth/hci_uart.h`
- Purpose: public internal header for HCI UART protocols and core glue.
- Important symbols/config: protocol IDs (`HCI_UART_QCA`, `HCI_UART_NOKIA`, etc.); `struct hci_uart_proto` callback ABI; `struct hci_uart` transport state; H4 receive descriptors `struct h4_recv_pkt` plus `H4_RECV_*` macros; flag bits for protocol/device state.
- Dependencies/integration: consumed by transport implementations and the common UART core; declares registration helpers, TX wakeup helpers, baudrate/flow-control helpers, and optional protocol init/deinit entry points gated by Kconfig.
- Risks/study notes: this header is effectively the ABI between UART protocol drivers and the common core; the `recv/enqueue/dequeue` contract and state-bit semantics are the key things to understand before reading protocol files.

## `sources/bpf-next/drivers/bluetooth/hci_vhci.c`
- Purpose: virtual HCI misc device (`/dev/vhci`) that lets userspace emulate a Bluetooth controller by exchanging raw HCI packets with the kernel.
- Important symbols/config: `struct vhci_data`; `vhci_create_device()` creates/registers an `HCI_VIRTUAL` controller from a vendor opcode; debugfs knobs `force_suspend`, `force_wakeup`, optional `msft_opcode`, `aosp_capable`, and `force_devcoredump`; `vhci_read/write/poll` implement the userspace transport.
- Dependencies/integration: integrates directly with `hci_core`, miscdevice, debugfs, workqueues, and devcoredump; setup propagates optional Microsoft/AOSP extension state into `hdev`.
- Risks/study notes: userspace protocol is simple but strict: first byte is packet type, vendor packet path is special controller creation, and `open_timeout` auto-creates a device after 1 second; good file to study HCI core expectations without real hardware complexity.

## `sources/bpf-next/drivers/bluetooth/virtio_bt.c`
- Purpose: virtio transport for Bluetooth HCI devices, with optional vendor-specific setup hooks for Zephyr, Intel, and Realtek virtual controllers.
- Important symbols/config: `struct virtio_bluetooth`; two virtqueues (`TX`, `RX`); `virtbt_rx_handle()` validates packet type/header minimums; `virtbt_probe()` inspects virtio config/features and chooses manufacturer/setup/shutdown/BDADDR callbacks.
- Dependencies/integration: relies on virtio core, `uapi/linux/virtio_bt.h`, and standard `hci_dev`; feature bits `VIRTIO_BT_F_VND_HCI`, `VIRTIO_BT_F_MSFT_EXT`, `VIRTIO_BT_F_AOSP_EXT`, `VIRTIO_BT_F_CONFIG_V2` directly affect controller capabilities exposed to the Bluetooth stack.
- Risks/study notes: RX path assumes one completed buffer per scheduled work run; packet validation is minimal but important; vendor setup is done via synchronous HCI commands, so transport readiness and queue lifecycle matter during probe/remove.

## `sources/bpf-next/drivers/bus/Kconfig`
- Purpose: top-level Kconfig menu for bus/interconnect drivers.
- Important symbols/config: declares selectable bus drivers and pulls in submenus via `source "drivers/bus/fsl-mc/Kconfig"` and `source "drivers/bus/mhi/Kconfig"`; several entries are `bool`, some `tristate`, and many encode architecture/OF/PM dependencies.
- Dependencies/integration: this file is the build-time inclusion point for the bus subtree; `CONFIG_ARM_CCI`, `CONFIG_FSL_MC_BUS`, `CONFIG_QCOM_SSC_BLOCK_BUS`, etc. control whether matching objects in `drivers/bus/Makefile` are built.
- Risks/study notes: indentation is mostly conventional, but a few entries use unusual spacing; for research, map symbols here directly to object lists in `drivers/bus/Makefile`.

## `sources/bpf-next/drivers/bus/Makefile`
- Purpose: build manifest for `drivers/bus`.
- Important symbols/config: `obj-$(CONFIG_...)` entries map Kconfig symbols to object files/subdirectories; unconditional `obj-y += mhi/` means the MHI subdir always participates and internally gates its objects.
- Dependencies/integration: ties directly to `drivers/bus/Kconfig`; `fsl-mc/` is built as a composite object directory when `CONFIG_FSL_MC_BUS=y`; some entries depend on `CONFIG_OF` or architecture symbols.
- Risks/study notes: useful for scoping compilation reach; if a symbol is enabled, this file shows the exact translation unit or subdir entered by Kbuild.

## `sources/bpf-next/drivers/bus/arm-cci.c`
- Purpose: ARM Cache Coherent Interconnect support, including discovery, optional CCI-400 port control, and platform population for PMU children.
- Important symbols/config: global `cci_ctrl_base/phys`; `cci_probe()` plus `cci_probed()` lazy init; under `CONFIG_ARM_CCI400_PORT_CTRL`, port descriptors, CPU-to-port mapping, `cci_disable_port_by_cpu()`, `__cci_control_port_by_*()`, and the assembly `cci_enable_port_for_self()`.
- Dependencies/integration: depends on DT matching, platform device population, low-level ARM cache/SMP code, and optionally exports port-control helpers to platform power-management code.
- Risks/study notes: the port-control path is extremely low-level and intentionally avoids normal locking assumptions; the naked assembly path is ABI-sensitive and worth studying with the surrounding data-layout assumptions (`offsetof`, validity-bit encoding).

## `sources/bpf-next/drivers/bus/arm-integrator-lm.c`
- Purpose: detects populated ARM Integrator/AP logic-module slots and populates child platform devices from DT.
- Important symbols/config: fixed expansion base/stride constants; `integrator_ap_lm_probe()` reads slot presence from the AP syscon decode register; `integrator_lm_populate()` walks DT children and populates the child whose resource base matches a detected slot.
- Dependencies/integration: depends on syscon/regmap, DT address resources, and `of_platform_default_populate`; match table binds `"arm,integrator-ap-lm"`.
- Risks/study notes: only four slots are scanned and slot detection is hardware-register driven; DT child resources must exactly align with computed base addresses to be populated.

## `sources/bpf-next/drivers/bus/brcmstb_gisb.c`
- Purpose: Broadcom STB GISB arbiter error/timeout/breakpoint handler with sysfs timeout control, panic/die diagnostics, and optional MIPS bus-error integration.
- Important symbols/config: per-SoC register offset tables; `struct brcmstb_gisb_arb_device`; `gisb_read/write`; `brcmstb_gisb_arb_decode_addr()` formats captured fault data; IRQ handlers for timeout/TEA/breakpoint; sysfs attribute `gisb_arb_timeout`.
- Dependencies/integration: platform driver with OF match data; uses notifier chains for panic/die and optional `mips_set_be_handler`; maintains a global list of arbiters to dump on fatal events.
- Risks/study notes: correctness depends on SoC-specific offset tables and optional high-address/master registers; breakpoint handler clears via `ARB_ERR_CAP_CLR`, which is notable and worth double-checking against hardware docs.

## `sources/bpf-next/drivers/bus/da8xx-mstpri.c`
- Purpose: board-specific programming of DA8xx master-priority registers to improve bus arbitration behavior.
- Important symbols/config: register/bitfield descriptor table `da8xx_mstpri_priority_list[]`; board override table currently only for `"ti,da850-lcdk"`; `da8xx_mstpri_probe()` maps registers and writes hardcoded priority values.
- Dependencies/integration: platform driver matched by `"ti,da850-mstpri"`; uses `of_machine_is_compatible()` to select board presets rather than DT properties or sysfs knobs.
- Risks/study notes: intentionally policy-heavy and not generalized; priority writes are static board hacks, so this is configuration code more than a reusable arbitration framework.

## `sources/bpf-next/drivers/bus/fsl-mc/Kconfig`
- Purpose: Kconfig menu for the Freescale/NXP Management Complex bus and optional userspace interface.
- Important symbols/config: `FSL_MC_BUS` enables the core bus infrastructure; `FSL_MC_UAPI_SUPPORT` adds userspace management support and depends on the bus.
- Dependencies/integration: selected from the parent `drivers/bus/Kconfig`; `GENERIC_MSI_IRQ` is selected for the bus, reflecting its interrupt model.
- Risks/study notes: small but important for understanding why the subtree pulls in MSI and why UAPI support is separately gated.

## `sources/bpf-next/drivers/bus/fsl-mc/Makefile`
- Purpose: build composition for the fsl-mc subsystem.
- Important symbols/config: `mc-bus-driver-objs` lists the objects folded into `mc-bus-driver.o`; `fsl-mc-uapi.o` is only added when `CONFIG_FSL_MC_UAPI_SUPPORT` is enabled.
- Dependencies/integration: mirrors `fsl-mc/Kconfig`; the ordering is meaningful for reading subsystem structure: bus core, sys/io, object APIs, allocator, MSI, and DPRC management.
- Risks/study notes: helpful map for the visible subset; several referenced source files are not in the prompt, so treat this as linkage context only.

## `sources/bpf-next/drivers/bus/fsl-mc/dpbp.c`
- Purpose: command wrapper API for DPBP objects in the Management Complex.
- Important symbols/config: `dpbp_open/close/enable/disable/reset/get_attributes`; all functions construct `struct fsl_mc_command`, encode headers, populate little-endian command params, call `mc_send_command()`, and decode responses.
- Dependencies/integration: thin object API layered on `fsl_mc_io` and command encoding helpers from `fsl-mc-private.h`; exported GPL symbols suggest use by other in-kernel DPAA2 drivers.
- Risks/study notes: nearly pure protocol marshalling code; safest place to learn MC command conventions and token lifecycle.

## `sources/bpf-next/drivers/bus/fsl-mc/dpcon.c`
- Purpose: Management Complex command wrapper API for DPCON objects.
- Important symbols/config: same open/close/enable/disable/reset/get_attributes pattern as DPBP, plus `dpcon_set_notification()` for DPIO/priority/user-context notification routing.
- Dependencies/integration: same MC command framework; decoded attributes include `qbman_ch_id` and `num_priorities`, showing DPCON’s role as a queue/congestion notification primitive.
- Risks/study notes: also thin marshalling code; `dpcon_set_notification()` is the main behavior-specific call worth following into users.

## `sources/bpf-next/drivers/bus/fsl-mc/dpmcp.c`
- Purpose: minimal Management Complex command wrapper API for DPMCP objects in the visible subset.
- Important symbols/config: only `dpmcp_open()` and `dpmcp_close()` are shown; same token-based command session pattern as sibling object APIs.
- Dependencies/integration: ties allocatable DPMCP objects to the common MC command transport.
- Risks/study notes: partial view only; since no exported annotations are shown here, avoid assuming the rest of the DPMCP API surface.

## `sources/bpf-next/drivers/bus/fsl-mc/dprc-driver.c`
- Purpose: active bus-management driver for DPRC containers: discover child objects, add/remove Linux devices, allocate IRQ pools, and react to container change interrupts.
- Important symbols/config: child sync helpers `dprc_remove_devices()` / `dprc_add_new_devices()` / `dprc_scan_objects()`; allocatable-object prioritization (`dpbp/dpmcp/dpcon` first); IRQ setup/teardown via `dprc_setup_irq()`, `enable_dprc_irq()`, `disable_dprc_irq()`; `dprc_probe()` and `dprc_remove()`.
- Dependencies/integration: depends on object APIs in `dprc.c`, resource-pool helpers in `fsl-mc-allocator.c`, MSI support, and generic `fsl_mc_device` add/remove infrastructure; registers as an `fsl_mc_driver` for object type `"dprc"`.
- Risks/study notes: this is the orchestration layer of the fsl-mc bus; interrupt-driven rescans race with object churn and explicitly tolerate `-ENXIO`; cleanup paths are nontrivial and worth tracing with resource ownership in mind.

## `sources/bpf-next/drivers/bus/fsl-mc/dprc.c`
- Purpose: Management Complex command wrapper API for DPRC containers, including object enumeration, IRQ programming, connection queries, and version-aware command selection.
- Important symbols/config: cached API version globals `dprc_major_ver/minor_ver`; core calls like `dprc_open/close/get_attributes/get_obj_count/get_obj`; interrupt controls `dprc_set_irq*`; versioned behavior in `dprc_reset_container()` and `dprc_get_obj_region()`.
- Dependencies/integration: foundational protocol layer consumed by `dprc-driver.c`; all behavior is mediated through MC command encoding/decoding and little-endian response structs from private headers.
- Risks/study notes: the static version cache is global, not per-MC-instance; command-ID selection changes with firmware API version, so compatibility logic here is central to any MC firmware study.

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-allocator.c`
- Purpose: resource-pool manager for allocatable fsl-mc objects (`dpbp`, `dpmcp`, `dpcon`) and preallocated MSI-backed IRQ resources.
- Important symbols/config: pool bookkeeping in `struct fsl_mc_resource_pool`; object add/remove helpers; `fsl_mc_resource_allocate/free()` generic pool API; consumer-facing `fsl_mc_object_allocate/free()`; IRQ pool creation via `fsl_mc_populate_irq_pool()` and per-device IRQ allocation via `fsl_mc_allocate_irqs()`.
- Dependencies/integration: tightly coupled to DPRC scanning: allocatable child objects are bound to this allocator driver first so later functional-device probes can request resources; also depends on the MC MSI domain implementation.
- Risks/study notes: resource correctness depends on list membership and `free_count/max_count` invariants; `fsl_mc_object_free()` nulls `consumer_link` but does not visibly remove the device link here, so link lifecycle likely depends on external flags/cleanup elsewhere.
