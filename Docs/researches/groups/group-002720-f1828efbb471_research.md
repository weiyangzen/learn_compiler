## `sources/bpf-next/drivers/net/wireless/admtek/adm8211.h`
- Purpose: hardware contract header for the ADM8211 PCI 802.11b MAC/BBP/RF path. It defines MMIO register layout (`struct adm8211_csr`), descriptor formats, EEPROM layout, SRAM offsets, TX header format, and the private driver state `struct adm8211_priv`.
- Important symbols/config: `ADM8211_SIG1/2` identify chip revisions; `ADM8211_CSR_READ/WRITE` wrap register access via `priv->map`; dense bitfield macros describe register programming for DMA (`PAR`, `NAR`, `IER`, `STSR`), RF/BBP control (`BBPCTL`, `SYNCTL`, `SYNRF`), and crypto (`WEPCTL`, `WESK`). `ADM8211_IDLE/IDLE_RX/RESTORE` are driver-side stop/start DMA macros that depend on cached `priv->nar`.
- ABI/binary-facing details: most wire/hardware structs are `__packed` and use explicit endianness (`__le32`, `__le16`), including RX/TX descriptors, EEPROM contents, and transmit header metadata. `ADM8211_SRAM(x)` switches layout by PCI revision, so SRAM offsets are revision-sensitive.
- Dependencies/integration: tied to PCI, DMA, skb handling, and mac80211 types (`ieee80211_supported_band`, channels, stats). This file is consumed by the implementation file that actually programs registers and fills descriptors.
- Risks/study notes: many fields are poorly documented or explicitly uncertain (`/* ? */`, `entry_control // huh??`), so behavior depends on reverse-engineered semantics. Macro helpers assume a local `priv` symbol and can hide sleeps/delays in control flow. Good study path: register groups, descriptor bits, EEPROM calibration fields, then revision-gated SRAM layout.

## `sources/bpf-next/drivers/net/wireless/ath/Kconfig`
- Purpose: top-level Kconfig menu for Atheros/Qualcomm wireless drivers under `drivers/net/wireless/ath`.
- Important symbols/config: `WLAN_VENDOR_ATH` gates the subtree; `ATH_COMMON` builds shared ath code; `ATH_DEBUG` and `ATH_TRACEPOINTS` enable debug/tracing hooks; two regulatory-testing toggles (`ATH_REG_DYNAMIC_USER_REG_HINTS`, `ATH_REG_DYNAMIC_USER_CERT_TESTING`) default to `n` and require `CFG80211_CERTIFICATION_ONUS`.
- Dependencies/integration: sources child Kconfig files for ath5k, ath9k, carl9170, ath6kl, ar5523, wil6210, ath10k, wcn36xx, ath11k, and ath12k. This file is the configuration entry point for all later Makefile object selection.
- Risks/study notes: the regulatory options are intentionally hard to enable and the help text warns against general use. Study this together with `ath/Makefile` to map symbols to built objects.

## `sources/bpf-next/drivers/net/wireless/ath/Makefile`
- Purpose: build map for the Atheros wireless subtree.
- Important symbols/config: `obj-*` lines connect config symbols to subdirectories and `ath.o`; `ath-objs` defines the shared core object list (`main.o`, `regd.o`, `hw.o`, `key.o`, DFS detectors). `ATH_DEBUG` and `ATH_TRACEPOINTS` append optional objects.
- Dependencies/integration: common ath code is a shared library-like object consumed by multiple Atheros drivers; subdrivers live in separate directories and are built independently from their own Kconfig symbols.
- Risks/study notes: `CFLAGS_trace.o := -I$(src)` is a special include-path adjustment for tracing headers; when tracing problems arise, this Makefile line is relevant.

## `sources/bpf-next/drivers/net/wireless/ath/ar5523/Kconfig`
- Purpose: configuration entry for the AR5523 USB driver.
- Important symbols/config: `CONFIG_AR5523` is tristate, depends on `MAC80211 && USB`, and selects `ATH_COMMON` plus `FW_LOADER`.
- Dependencies/integration: the `FW_LOADER` select matches the implementation’s explicit firmware request for `ar5523.bin`; `MAC80211` reflects that the driver registers as a mac80211 device.
- Risks/study notes: help text already signals USB dongle scope and specific product families. This symbol directly controls `ar5523.o` in the local Makefile.

## `sources/bpf-next/drivers/net/wireless/ath/ar5523/Makefile`
- Purpose: minimal build rule for the AR5523 driver.
- Important symbols/config: `obj-$(CONFIG_AR5523) := ar5523.o`.
- Dependencies/integration: the entire driver is a single compilation unit, so `ar5523.c` contains probe, firmware, data path, and mac80211 operations; headers only provide protocol/layout definitions.
- Risks/study notes: single-object organization makes the driver easy to locate but harder to isolate by subsystem during study.

## `sources/bpf-next/drivers/net/wireless/ath/ar5523/ar5523.c`
- Purpose: full USB/mac80211 driver for AR5523 dongles, including firmware upload, firmware command transport, RX/TX URB management, mac80211 ops, and USB probe/disconnect.
- Important symbols/config: command path centers on `ar5523_cmd*`, `ar5523_config*`, `ar5523_get_status/capability`; RX command replies are handled in `ar5523_cmd_rx_cb` and data RX in `ar5523_data_rx_cb`. TX path uses `ar5523_tx`, `ar5523_tx_work_locked`, and watchdog recovery via `ar5523_tx_wd_timer/work`. Startup flows through `ar5523_probe` -> `ar5523_host_available` -> capability/status fetch -> `ieee80211_register_hw`, and runtime start flows through `ar5523_start`.
- Dependencies/integration: depends heavily on USB bulk URBs, coherent command buffers, workqueues/timers, mac80211 callbacks, and command/descriptor layouts from `ar5523.h` and `ar5523_hw.h`. It registers only station mode and 2.4 GHz channels/rates.
- ABI/binary-facing details: command protocol is big-endian and firmware-driven; TX prep pushes an `ar5523_chunk` and `ar5523_tx_desc` into skb headroom, RX strips a trailing `ar5523_rx_desc`. Firmware loading sends block metadata over the command pipe and raw block data over the data pipe.
- Risks: the file explicitly admits reverse-engineered “magic numbers” and minimal functionality. Several operations ignore or only log failures during start. `init_completion(&cmd->done)` appears only in TX command allocation, but command paths call `wait_for_completion_timeout()` repeatedly without an obvious `reinit_completion()`, which is worth checking against completion semantics. Concurrency is split across mutexes, spinlocks, atomics, timers, and USB callbacks, so teardown ordering is critical.
- Study notes: read in four passes: firmware/command protocol, RX/TX URB lifecycle, mac80211 control path (`start`, `stop`, `config`, `bss_info_changed`), then probe/disconnect and resource cleanup.

## `sources/bpf-next/drivers/net/wireless/ath/ar5523/ar5523.h`
- Purpose: driver-local state and constants for AR5523.
- Important symbols/config: USB pipe IDs/macros, timeouts, queue sizes, firmware filename, command/data IDs, watchdog/flush timeouts, and flag bits (`AR5523_HW_UP`, `AR5523_USB_DISCONNECTED`, `AR5523_CONNECTED`). Core structs are `ar5523_tx_cmd`, `ar5523_tx_data`, `ar5523_rx_data`, and `struct ar5523`.
- Dependencies/integration: `struct ar5523` ties together USB state, mac80211 `hw`, workqueue/work items, TX/RX lists, counters, RX sizing, band/channel/rate tables, and the active `vif`. `ar5523.c` depends on these fields directly.
- Risks/study notes: `ar5523_err()` suppresses errors after hot-unplug, which is useful operationally but can hide shutdown-time bugs. `ar5523_tx_data` must fit in `IEEE80211_TX_INFO_DRIVER_DATA_SIZE`; the implementation enforces that with `BUILD_BUG_ON`.

## `sources/bpf-next/drivers/net/wireless/ath/ar5523/ar5523_hw.h`
- Purpose: on-wire/on-device protocol header for AR5523 firmware communication.
- Important symbols/config: packed big-endian command headers (`struct ar5523_cmd_hdr`), firmware block transfer metadata, data chunk framing, RX/TX descriptors, connection/rate/filter/reset commands, capability/status/config enums, power-state enums, and constants like `AR5523_MAX_RXCMDSZ`/`TXCMDSZ`.
- ABI/binary-facing details: almost everything is shared with device firmware, so endianness and packing are central. Command codes (`WDCMSG_*`) define the host-target RPC surface; `ce`-style metadata is not here, this is a separate USB firmware protocol.
- Dependencies/integration: consumed almost entirely by `ar5523.c`; config enums like `CFG_*`, `CAP_*`, and `ST_*` drive runtime setup/query logic there.
- Risks/study notes: comments warn that message definitions are for firmware rev 1.5 and differ in 1.6, so protocol drift is a real compatibility risk. This file is the best place to understand what the driver can ask the firmware to do before reading control-path code.

## `sources/bpf-next/drivers/net/wireless/ath/ath.h`
- Purpose: shared Atheros common-layer header used across multiple ath drivers.
- Important symbols/config: defines common device state (`struct ath_common`), register access abstraction (`struct ath_ops`), power-save hooks (`struct ath_ps_ops`), regulatory model, crypt capabilities/key layout, ANI/cycle counters, bus types, and the `ATH_DEBUG` bitmask taxonomy. Logging wrappers (`ath_err`, `ath_dbg`, etc.) are also here.
- Dependencies/integration: this is the interface built by `ath.o` from the top-level Makefile. Subdrivers select `ATH_COMMON` and then share common regulatory, key-cache, and debug infrastructure through these declarations.
- Risks/study notes: many APIs are only declared here, not implemented in the provided subset. `ath_dbg` compiles to a no-op stub when `CONFIG_ATH_DEBUG` is off, so code may rely on debug-only assertions/logging disappearing in production.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/Kconfig`
- Purpose: configuration matrix for ath10k core plus bus variants and optional features.
- Important symbols/config: `ATH10K` selects `ATH_COMMON`, `CRC32`, `WANT_DEV_COREDUMP`, and `ATH10K_CE`; bus backends are split into `ATH10K_PCI`, `AHB`, `SDIO`, `USB`, and `SNOC`. Optional features include debug, debugfs, LEDs, spectral scan, tracing, and DFS certification mode.
- Dependencies/integration: the config symbols map directly onto object groups in `ath10k/Makefile`, including core, bus-specific frontends, CE transport, and optional tracing/debug/coredump modules.
- Risks/study notes: `ATH10K_USB` is explicitly marked experimental; `ATH10K_AHB` depends on `ATH10K_PCI` because it reuses PCI transport/core logic, which is an important architectural clue before reading `ahb.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/Makefile`
- Purpose: build definition for ath10k core and its bus-specific modules.
- Important symbols/config: `ath10k_core-y` lists the main protocol/firmware layers (`htc`, `htt`, `wmi`, `bmi`, `hw`, etc.); optional objects are added for spectral, testmode, tracing, thermal, LEDs, debugfs, PM/WoW, coredump, and CE. Separate final modules exist for PCI, SDIO, USB, and SNOC, with AHB built as an extra object under the PCI module.
- Dependencies/integration: this confirms ath10k’s layered design: common core + transport/bus adaptation. `ce.o`, `bmi.o`, and `ahb.o` belong to that boot/transport boundary.
- Risks/study notes: `CFLAGS_trace.o := -I$(src)` again signals special trace header inclusion. The fact that AHB is linked into `ath10k_pci.o` reflects code reuse, not literal PCI hardware dependency.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/ahb.c`
- Purpose: AHB platform/bus frontend for ath10k on `qcom,ipq4019-wifi`, handling clocks, resets, MMIO resources, interrupt wiring, target wake/reset, and registration with ath10k core.
- Important symbols/config: `ath10k_ahb_{read32,write32}` and TCSR/GCC helpers wrap MMIO; `ath10k_ahb_clock_*` and `ath10k_ahb_rst_ctrl_*` manage platform resources; `ath10k_ahb_prepare_device` sequences clocks, scratch-register programming, reset release, host-ready flag, and target-init wait. `ath10k_ahb_hif_ops` and `ath10k_ahb_bus_ops` connect this backend to the generic ath10k core/PCI CE code.
- Dependencies/integration: strongly depends on reused PCI helpers (`ath10k_pci_*`) for CE pipes, IRQ flow, resource setup, NAPI, and HIF operations. Also depends on DT match data, platform resources, common ath10k core registration, and AHB constants from `ahb.h`.
- ABI/binary-facing details: writes target-visible scratch and core-control registers, translates target CPU addresses for QCA4019 CE access, and manipulates reset/clock hardware in a specific order. The probe path reads `SOC_CHIP_ID_ADDRESS` after bringing the target up.
- Risks: error handling spans multiple subsystems and must unwind clocks, resets, IRQs, CE resources, and core objects in the right order. AHB reuses PCI-private state (`ath10k_pci_priv(ar)->ahb[0]`), so struct layout coupling is high. The halt/reset sequence uses hardcoded register offsets and timing sleeps; platform variation risk is concentrated here.
- Study notes: read with `ahb.h` first, then trace probe -> resource init -> IRQ -> prepare device -> `ath10k_core_register`; afterwards compare with other bus frontends if needed.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/ahb.h`
- Purpose: AHB-specific state and register constants for ath10k.
- Important symbols/config: `struct ath10k_ahb` stores platform device, mapped memory regions, IRQ, three clocks, and five reset controls. Under `CONFIG_ATH10K_AHB`, the header defines GCC/TCSR base addresses, scratch/core/halt registers, halt timing, and exported `ath10k_ahb_init/exit`.
- Dependencies/integration: `ahb.c` uses this state directly for resource acquisition and reset/clock sequencing. The non-AHB stub implementations allow common code to call `ath10k_ahb_init/exit` unconditionally.
- Risks/study notes: register constants are very platform-specific; mistakes here are catastrophic rather than recoverable. Keep this file paired with `ahb.c` while studying reset and halt flow.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/bmi.c`
- Purpose: implementation of the Bootloader Messaging Interface used before normal firmware runtime is active.
- Important symbols/config: `ath10k_bmi_start/done` gate one-time BMI use via `ar->bmi.done_sent`; core operations are target-info fetch, memory/register read-write, code execution, LZ stream/data download, fast firmware download, and app-start programming. `ath10k_hif_exchange_bmi_msg()` is the transport abstraction used everywhere.
- Dependencies/integration: depends on `bmi.h` protocol structs, `hif.h` transport, and ath10k core state/hardware params. This is a boot-phase layer; once `BMI_DONE` is sent, later calls reject with `-EBUSY`.
- ABI/binary-facing details: commands are little-endian on wire; memory transfers are chunked to `BMI_MAX_DATA_SIZE` or `BMI_MAX_LARGE_DATA_SIZE`, with 4-byte rounding requirements for some paths. `ath10k_bmi_fast_download()` handles tail padding explicitly and reopens a fake LZ stream to flush target caches.
- Risks/study notes: command availability is stateful and irreversible after `BMI_DONE`. SDIO has a special `TARGET_VERSION_SENTINAL` path, so not all transports behave identically. Pointer arithmetic on `void *buffer` is used repeatedly; acceptable in kernel/GNU C, but worth noting when porting ideas elsewhere.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/bmi.h`
- Purpose: BMI protocol definition header shared by ath10k boot code.
- Important symbols/config: command IDs (`enum bmi_cmd_id`), max transfer sizes, packed `struct bmi_cmd` and `union bmi_resp`, target-info structs, segmented-file metadata, timeout, and helper macros `ath10k_bmi_read32/write32`.
- Dependencies/integration: this is consumed by `bmi.c` and by broader ath10k boot code through exported function declarations. It depends on `core.h` for host-interest address helpers and ath10k state.
- ABI/binary-facing details: `struct bmi_cmd` uses a packed union with flexible payloads sized to `BMI_MAX_CMDBUF_SIZE`; response formats are likewise packed and on-wire little-endian. `struct ce_pipe_config` and `ce_service_to_pipe` are explicitly shared with firmware.
- Risks/study notes: several enum aliases intentionally reuse numeric values (`BMI_GET_TARGET_ID`/`BMI_GET_TARGET_INFO`, `READ_SOC_REGISTER`/`READ_SOC_WORD`). The BMI phase is a strict boot-time ABI; size/endian mismatches here would break firmware bring-up immediately.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/ce.c`
- Purpose: low-level Copy Engine implementation for ath10k’s host-target transport rings, covering ring programming, DMA descriptor management, completion handling, interrupt control, and ring allocation/free.
- Important symbols/config: helpers abstract register accesses and CE-specific fields; major operations are `ath10k_ce_send*`, `ath10k_ce_rx_post_buf`, completion walkers for recv/send, revoke/cancel helpers, per-engine interrupt service, ring init/deinit, pipe alloc/free, and optional RRI DDR support. There are separate ops tables for 32-bit descriptors and WCN3990-style 64-bit descriptors.
- Dependencies/integration: depends on `ce.h` interfaces/types, HIF/core hardware descriptions (`ar->hw_ce_regs`, `ar->hw_params`, `ar->regs`), and bus ops supplied by PCI/AHB/SNOC frontends. This is the transport substrate under BMI/HTC/HTT.
- ABI/binary-facing details: descriptor formats and register layouts are hardware ABI. Rings must be power-of-two sized and aligned to `CE_DESC_RING_ALIGN`. Shadow write-index registers and DDR-based read-index reporting are optional hardware features selected from runtime `hw_params`.
- Risks: ring arithmetic and locking are delicate; several paths special-case CE5 or disabled interrupts. Some free paths use fixed `sizeof(struct ce_desc)` or `sizeof(struct ce_desc_64)` assumptions, so mismatching alloc/free ops would be severe. The code relies on cached hardware indices for performance; stale index handling is intentional and subtle.
- Study notes: start with the ring invariants in `struct ath10k_ce_ring`, then trace send path, receive-post/completion path, interrupt service, and finally pipe allocation plus 32-bit vs 64-bit ops split.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/ce.h`
- Purpose: public interface and type definitions for ath10k Copy Engine support.
- Important symbols/config: descriptor layouts (`ce_desc`, `ce_desc_64`), ring/pipe/CE state structs, send/recv APIs, interrupt APIs, CE attributes, pipe configuration shared with firmware, ring arithmetic macros, and register-derived interrupt-summary helpers.
- Dependencies/integration: used by `ce.c` plus higher ath10k transport layers that allocate/configure CE pipes. `ath10k_bus_ops` lets each bus backend provide raw MMIO access.
- ABI/binary-facing details: descriptor field widths, `CE_DESC_ADDR_MASK`, metadata bit extraction, and `struct ce_pipe_config`/`ce_service_to_pipe` are all hardware/firmware facing. `ath10k_ce_base_address()` and `COPY_ENGINE_ID()` encode CE register layout assumptions.
- Risks/study notes: comments document key ring invariants and direction semantics; those are essential for understanding `ce.c`. `CE_DESC_FLAGS_META_DATA_MASK` and `_LSB` are runtime macros depending on `ar->hw_values`, so descriptor metadata handling is hardware-generation dependent rather than fixed.
