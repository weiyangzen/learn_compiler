## `sources/bpf-next/drivers/firmware/ti_sci.c`
- Purpose: TI System Control Interface transport/ops driver. It binds a mailbox-backed firmware endpoint into a `struct ti_sci_handle`, exposes device/clock/PM/resource/IRQ/RM/processor operations, and publishes handle lookup helpers for other drivers.
- Important symbols: `ti_sci_xfer`/`ti_sci_xfers_info` implement a preallocated request pool with semaphore + bitmap + spinlock; `ti_sci_info` is the live instance; `ti_sci_get_one_xfer()`, `ti_sci_do_xfer()`, `ti_sci_put_one_xfer()` are the core request lifecycle; `ti_sci_setup_ops()` populates all function tables in `handle.ops`.
- Dependencies/integration: depends on mailbox (`mbox_send_message`, RX callback), DT matching (`ti,k2g-sci`, `ti,am654-sci`), PM/suspend hooks, restart/sys-off handlers, and protocol layouts from `ti_sci.h` plus external public interfaces from `linux/soc/ti/ti_sci_protocol.h`. `ti_sci_probe()` initializes channels, queries firmware revision/capabilities, registers PM/reboot hooks, adds the instance to the global `ti_sci_list`, and populates child platform devices.
- Risks/study notes: protocol correctness relies on firmware echoing a sane 8-bit `hdr->seq`; RX fast-path trusts that sequence enough to index the preallocated array after only a bitmap check. Many command helpers reuse one shared buffer for TX/RX, so request/response struct casts are ABI-sensitive. Suspend behavior is capability-gated (`fw_caps`) and has special no-response handling for Partial-IO plus atomic polling in noirq contexts. Resource helpers at the end are local allocators over firmware-assigned ranges, not dynamic firmware allocation.

## `sources/bpf-next/drivers/firmware/ti_sci.h`
- Purpose: packed wire-format definitions for the TI SCI mailbox protocol used by `ti_sci.c`.
- Important symbols/config: message IDs for generic/device/clock/LPM/RM/IRQ/NAVSS/UDMAP/processor control; `struct ti_sci_msg_hdr` with request/response flag bits; packed request/response structs for each command family; capability bits such as `MSG_FLAG_CAPS_LPM_PARTIAL_IO`, `MSG_FLAG_CAPS_LPM_DM_MANAGED`, `MSG_FLAG_CAPS_IO_ISOLATION`.
- Dependencies/integration: consumed directly by the driver as binary ABI. The `__packed` layouts, `u8/u16/u32/u64` field widths, and `GENMASK*`-based bit definitions are the contract with firmware.
- Risks/study notes: several requests use 8-bit IDs with `255` as an escape to 32-bit extension fields (`clk_id_32`, `parent_id_32`), which callers must mirror exactly. `valid_params` bitfields are part of the ABI for IRQ/ring/UDMAP requests. This header mixes older `TI_SCI_MSG_*` and newer `TISCI_MSG_*` names for some UDMAP commands, so symbol selection matters when tracing call sites.

## `sources/bpf-next/drivers/firmware/trusted_foundations.c`
- Purpose: ARM Trusted Foundations firmware shim. It registers `firmware_ops` so generic ARM power-management code can enter TF low-power modes and, when enabled, perform secure L2X0 cache maintenance.
- Important symbols: `tf_generic_smc()` is the raw SMC wrapper with inline ARM assembly; `tf_set_cpu_boot_addr()` stores the resume vector; `tf_prepare_idle()` maps generic TF PM modes to firmware SMC arguments; `tf_cache_write_sec()` overrides `outer_cache.write_sec` under `CONFIG_CACHE_L2X0`.
- Dependencies/integration: depends on ARM firmware infrastructure (`register_firmware_ops`), optional L2X0 outer-cache support, and DT discovery of `"tlm,trusted-foundations"` via `of_register_trusted_foundations()`.
- Risks/study notes: global state (`tf_idle_mode`, `cpu_boot_addr`) is shared and unsynchronized. DT registration panics if TF version properties are missing. The secure cache hook only handles `L2X0_CTRL`, so the integration surface is intentionally narrow and ARM/L2X0-specific.

## `sources/bpf-next/drivers/firmware/turris-mox-rwtm.c`
- Purpose: firmware driver for the Turris MOX rWTM mailbox. It exposes manufacturing data through sysfs, hardware RNG through `hwrng`, and optionally an ECDSA signing key backed by firmware.
- Important symbols: `struct mox_rwtm` holds the mailbox client, coherent DMA buffer, completion, board info, and optional public key. `mox_rwtm_exec()` sends one mailbox command and decodes status via `mox_get_status()`. `mox_get_board_info()` decodes serial/version/RAM/MAC fields. Under `CONFIG_TURRIS_MOX_RWTM_KEYCTL`, `mox_rwtm_sign()` and `mox_register_signing_key()` convert the firmware’s 521-bit ECC word format into binary key/signature blobs.
- Dependencies/integration: depends on Armada 37xx rWTM mailbox ABI structs, coherent DMA, `hw_random`, sysfs, and optional `turris-signing-key` keyctl support. Probe allocates the DMA buffer, requests the mailbox, fetches board info/public key, checks RNG support, registers HWRNG, and creates a compatibility symlink under `/sys/firmware`.
- Risks/study notes: visible code never reinitializes `cmd_done` before a new command, while RX drops replies if `completion_done()` is already true; as shown, that makes the completion lifecycle look fragile after the first command. All commands serialize through one mutex and one DMA buffer, so throughput is intentionally single-flight. ECC helpers are byte-order/bit-width sensitive and rely on firmware’s 521-bit representation.

## `sources/bpf-next/drivers/firmware/xilinx/Kconfig`
- Purpose: build-time enablement for Xilinx ZynqMP firmware support.
- Important symbols/config: `CONFIG_ZYNQMP_FIRMWARE` gates the core interface and defaults to `y` on `ARCH_ZYNQMP`; `CONFIG_ZYNQMP_FIRMWARE_DEBUG` enables debugfs PM API injection and depends on both the core driver and `DEBUG_FS`.
- Dependencies/integration: selects `MFD_CORE`; menu is restricted to `ARCH_ZYNQMP`.
- Risks/study notes: debug support is explicitly optional and non-default, which matches the debugfs-only control surface in `zynqmp-debug.c`.

## `sources/bpf-next/drivers/firmware/xilinx/Makefile`
- Purpose: object composition for the Xilinx firmware subtree.
- Important symbols/config: core firmware build includes `zynqmp.o`, `zynqmp-ufs.o`, and `zynqmp-crypto.o` under `CONFIG_ZYNQMP_FIRMWARE`; `zynqmp-debug.o` is added only with `CONFIG_ZYNQMP_FIRMWARE_DEBUG`.
- Dependencies/integration: `zynqmp-ufs` and `zynqmp-crypto` are not independent toggles here; they ride on the main firmware config.
- Risks/study notes: this file shows feature partitioning, but the actual core `zynqmp.o` implementation is outside the provided subset.

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp-crypto.c`
- Purpose: exported wrapper layer for firmware-backed crypto/security services on ZynqMP/Versal platforms.
- Important symbols: `zynqmp_pm_aes_engine()` and `zynqmp_pm_sha_hash()` forward to `zynqmp_pm_invoke_fn()`. `xlnx_get_crypto_dev_data()` selects per-family feature data after checking family info and feature availability. The `versal_pm_aes_*` functions are thin wrappers for AES key programming and AES-GCM operation stages.
- Dependencies/integration: entirely dependent on the platform management firmware API in `linux/firmware/xlnx-zynqmp.h`; all 64-bit addresses are split into upper/lower 32-bit arguments before the SMC/firmware call path.
- Risks/study notes: validation is minimal by design; callers must provide valid firmware-visible buffers and interpret firmware status codes. `xlnx_get_crypto_dev_data()` expects a sentinel-terminated feature table (`feature->family == 0`) and returns `ERR_PTR()` on either family lookup or feature-gate failure.

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp-debug.c`
- Purpose: debugfs command surface for manually invoking ZynqMP PM APIs and inspecting responses.
- Important symbols: `pm_api_list` maps API names to IDs; `get_pm_api_id()` accepts either symbolic names or numeric IDs; `process_api_request()` switches over supported PM calls and formats any return data into `debugfs_buf`; file ops expose one debugfs file `pm` under `zynqmp-firmware/`.
- Dependencies/integration: depends on the public ZynqMP firmware API wrappers plus `debugfs`. `zynqmp_pm_api_debugfs_init()`/`exit()` provide the lifecycle hooks used by the core firmware driver.
- Risks/study notes: `debugfs_buf` is a single global page-sized buffer with no locking, so concurrent users can race and overwrite each other’s output. Argument parsing silently maps invalid tokens to `0` via `zynqmp_pm_argument_value()`, which is convenient for ad hoc testing but unsafe as a strict interface. This is clearly a debugging tool, not a stable ABI.

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp-debug.h`
- Purpose: tiny integration header for the debugfs helper module.
- Important symbols/config: exposes `zynqmp_pm_api_debugfs_init()`/`zynqmp_pm_api_debugfs_exit()` when `CONFIG_ZYNQMP_FIRMWARE_DEBUG` is reachable, otherwise compiles to inline no-ops.
- Dependencies/integration: uses `IS_REACHABLE()` so built-in/module combinations still behave correctly.
- Risks/study notes: this header is only a compile-time gate; all runtime behavior lives in `zynqmp-debug.c`.

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp-ufs.c`
- Purpose: small firmware-backed helper layer for UFS bring-up/status on Xilinx platforms.
- Important symbols: hard-coded secure register node IDs and offsets; `zynqmp_pm_is_mphy_tx_rx_config_ready()` checks `TXRX_CFGRDY`; `zynqmp_pm_is_sram_init_done()` checks SRAM init completion; `zynqmp_pm_set_sram_bypass()` modifies SRAM CSR bits; `zynqmp_pm_get_ufs_calibration_values()` reads an eFuse cache calibration value.
- Dependencies/integration: depends on secure register access helpers from the ZynqMP firmware layer (`zynqmp_pm_sec_read_reg`, `zynqmp_pm_sec_mask_write_reg`) and exports these helpers for UFS-related consumers elsewhere.
- Risks/study notes: register node IDs, offsets, and bit masks are fixed firmware/hardware ABI. There is no local platform probing in this file, so correctness depends on the surrounding ZynqMP firmware stack only exposing it on matching hardware.
