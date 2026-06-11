## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_msg.c`
- Purpose: core Broadcom Valkyrie message-queue transport for miscdevice I/O, heartbeat monitoring, context/session lifecycle, queue sync from BARs, and matching host requests to firmware responses.
- Key symbols: `get_q_num`/`set_q_num`/`get_msg_id` encode `trans_id`; `bcm_vk_sync_msgq()` imports queue layout from BAR1; `bcm_to_v_msg_enqueue()` writes blocks into MMIO queues and rings doorbells; `bcm_to_h_msg_dequeue()` drains firmware responses and matches them via `msg_id`; `bcm_vk_open/read/write/poll/release` implement userspace API.
- Dependencies/integration: depends on `bcm_vk_msg.h` queue/context types, `bcm_vk_sg_*()` for DMA SG conversion, and device helpers like `vkread32`, `vkwrite32`, `bcm_vk_blk_drv_access`, workqueues, delayed work, and miscdevice plumbing from `bcm_vk.h`.
- Risks: many paths assume firmware/MMIO indices remain sane; corrupted `rd_idx`/`wr_idx` trigger driver block and host alerts. Pending-queue/message-id bookkeeping is lock-heavy and easy to leak if error paths diverge. `release()` busy-waits up to 2s for DMA drain. Static `seq_num` in enqueue is not synchronized independently.
- Study notes: trace the request lifecycle through `write()` -> pending queue -> `enqueue()` -> IRQ/workqueue -> `bcm_to_h_msg_dequeue()` -> `read()`. Heartbeat failure escalates into access block plus host alert, not recovery.

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_msg.h`
- Purpose: local ABI for bcm-vk messaging, queue metadata, per-open context state, pending work entries, and DMA-related message layout.
- Key symbols: `struct bcm_vk_msgq` mirrors device queue control in shared memory; `struct vk_msg_blk` is the fixed 16-byte transport unit; `struct bcm_vk_ctx` tracks per-file session/pid/waitqueue; `struct bcm_vk_wkent` holds original request, response, and SG DMA state.
- Dependencies/integration: includes UAPI `linux/misc/bcm_vk.h` plus local `bcm_vk_sg.h`; constants like `VK_MSGQ_MAX_NR`, `VK_MSGQ_PER_CHAN_MAX`, `VK_SIMPLEX_MSG_ID`, `VK_FID_*`, `VK_CMD_*` shape both transport and userspace-visible semantics.
- Risks: `to_v_msg[] __counted_by(to_v_blks)` relies on callers sizing allocations correctly; queue-size comments imply power-of-two ring logic via `q_mask`, so bad firmware-advertised sizes would break indexing.
- Study notes: this header is the best map for the driver’s internal protocol: queue count limits, message fields, and shutdown/init/transfer function IDs all live here.

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_sg.c`
- Purpose: converts userspace buffer descriptors into DMA-mapped scatter-gather lists consumable by Valkyrie firmware, and frees them after completion.
- Key symbols: `bcm_vk_dma_alloc()` pins user pages with `get_user_pages_fast()`, coalesces contiguous DMA mappings into SG entries capped at `BCM_VK_MAX_SGL_CHUNK`, rewrites `_vk_data.address` to the coherent SG list DMA handle, and shrinks `_vk_data.size` to SG metadata size; `bcm_vk_sg_alloc/free()` wrap multi-plane handling.
- Dependencies/integration: called from `bcm_vk_write()` for `VK_FID_TRANS_BUF`; uses `_vk_data` and `struct bcm_vk_dma` from `bcm_vk_sg.h`, Linux DMA APIs, and the driver later optionally embeds SG data in-band into message blocks.
- Risks: failure paths are delicate: page pinning, DMA mapping, and coherent allocation must all unwind correctly. Partial failures free pages or mappings but rely on higher-level cleanup for already-prepared earlier planes. User memory pinning and DMA direction correctness are security/stability sensitive.
- Study notes: the SG list format written into coherent memory is little-endian-by-layout `u32` metadata followed by packed `_vk_data` entries; this file is key for understanding buffer-transfer ABI rewriting.

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_sg.h`
- Purpose: declares DMA SG bookkeeping structs and the internal `_vk_data` descriptor format used for transfer messages.
- Key symbols: `struct bcm_vk_dma` stores pinned pages, coherent SG list pointer/length, DMA handle, and direction; `_vk_data` is a packed `{ u32 size; u64 address; }` tuple; `SGLIST_*` offsets define the in-memory SG header layout.
- Dependencies/integration: used by both message transport and SG conversion code; included by `bcm_vk_msg.h` so work entries can embed DMA state.
- Risks: `_vk_data` is packed and contains a 64-bit field, so callers use unaligned helpers; direct field access in other code must respect that ABI.
- Study notes: this header documents the exact SG list wire format better than the implementation comments elsewhere.

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_tty.c`
- Purpose: exposes BAR1-backed tty channels as Linux TTY devices, using either IRQ-driven or timer-polled work to move bytes between circular buffers and the tty layer.
- Key symbols: BAR offset macros derive per-channel MMIO locations; `bcm_vk_tty_wq_handler()` drains firmware-to-host circular buffers into `tty_insert_flip_char()` and updates read indices; `bcm_vk_tty_write()` pushes bytes host-to-card and rings a TTY doorbell; `bcm_vk_tty_init/exit()` register/unregister the tty driver and per-port devices.
- Dependencies/integration: relies on `struct bcm_vk`/`struct bcm_vk_tty` definitions from `bcm_vk.h`, Linux tty core APIs, MMIO access helpers, workqueues, and a fallback polling timer when IRQ mode is unavailable.
- Risks: `write_room()` simply returns `to_size - 1` and does not inspect firmware read position, so it reports nominal capacity rather than actual free space. Read-side corruption is only logged on invalid `wr`; no recovery beyond skipping.
- Study notes: open captures BAR-backed queue sizes and indices from device shadow registers; close stops polling when last opener leaves; `bcm_vk_tty_terminate_tty_user()` forcibly kills attached user processes.

## `sources/bpf-next/drivers/misc/bh1770glc.c`
- Purpose: I2C driver for BH1770GLC / SFH7770 ambient-light and proximity sensors, exposing sysfs controls/results and managing power, IRQs, calibration, thresholds, and persistence filtering.
- Key symbols: `struct bh1770_chip` holds runtime state; `bh1770_detect()` distinguishes ROHM vs OSRAM variants and sets correction coefficients; `bh1770_chip_on/off()`, `bh1770_lux_*`, and `bh1770_prox_*` implement measurement/control; `bh1770_irq()` handles threaded interrupt flow and reschedules delayed proximity fallback work.
- Dependencies/integration: uses I2C SMBus ops, runtime PM, regulator bulk APIs, platform data (`bh1770_platform_data`), sysfs attributes, and waitqueues for first-lux-result synchronization.
- Risks: sysfs is the main userspace ABI here, and many setters assume chip mutex plus runtime-PM state are coherent. Several helper return values are ignored in internal flows. Proximity logic intentionally fakes “no proximity” via delayed work because hardware lacks a matching interrupt, so behavior depends on timing.
- Study notes: the important model is “raw hardware value -> adjusted/calibrated logical value”; thresholds written to hardware are reverse-transformed. Power-on starts ALS unconditionally because proximity logic depends on ambient-light context.

## `sources/bpf-next/drivers/misc/c2port/Kconfig`
- Purpose: Kconfig entry point for Silicon Labs C2 programming support and the optional Duramar 2150 board-specific transport.
- Key symbols/config: `C2PORT` builds `c2port_core`; `C2PORT_DURAMAR_2150` depends on `X86` and enables the specific onboard microcontroller transport module.
- Dependencies/integration: board driver is only visible when the core menuconfig is enabled.
- Risks/study notes: help text makes the split explicit: core plus a client/transport module are both needed for actual hardware use.

## `sources/bpf-next/drivers/misc/c2port/Makefile`
- Purpose: binds Kconfig symbols to build outputs for the C2 subsystem.
- Key symbols/config: `obj-$(CONFIG_C2PORT) += core.o`; `obj-$(CONFIG_C2PORT_DURAMAR_2150) += c2port-duramar2150.o`.
- Dependencies/integration: the board transport is a separate module layered on the common core.
- Risks/study notes: simple but confirms the architecture is “core protocol + hardware-specific frontend”.

## `sources/bpf-next/drivers/misc/c2port/c2port-duramar2150.c`
- Purpose: hardware transport for the Eurotech Duramar 2150, mapping generic C2 bit-banging operations onto fixed x86 I/O ports.
- Key symbols: `DATA_PORT`/`DIR_PORT` and `C2D`/`C2CK` define the electrical interface; `duramar2150_c2port_ops` supplies line-direction and line-state callbacks plus flash geometry (`512 * 30` bytes).
- Dependencies/integration: registers with the generic core via `c2port_device_register("uc", ...)`; uses legacy port I/O (`inb/outb`) and reserves the 0x325-0x326 region.
- Risks: global `update_lock` serializes register access but there is no device-specific state beyond the singleton. Port addresses are hard-coded. Geometry is trusted, not discovered.
- Study notes: access-off explicitly forces both lines to input/high-Z, matching the comment that this matters electrically when idle.

## `sources/bpf-next/drivers/misc/c2port/core.c`
- Purpose: generic Silicon Labs C2 core implementing the wire protocol, sysfs control surface, flash read/write/erase flows, and registration API for hardware backends.
- Key symbols: low-level protocol helpers `c2port_reset`, `c2port_write_ar/dr`, `c2port_read_ar/dr`, `c2port_poll_in_busy`, `c2port_poll_out_ready`; sysfs attributes like `access`, `reset`, `dev_id`, `flash_access`, `flash_erase`; binary attribute `flash_data`; exported `c2port_device_register/unregister`.
- Dependencies/integration: depends on backend `struct c2port_ops` callbacks from `linux/c2port.h`; creates a `c2port` class device and per-port sysfs/binfs interface; uses IDR for dynamic numbering.
- Risks: protocol timing relies on local IRQ disabling and microsecond delays. Many flash operations return `-EBUSY` for protocol status mismatches, so user-visible failure causes are coarse. `device_destroy(c2port_class, c2dev->id)` uses the ID directly as devt, matching `device_create(..., 0, ...)` style but worth noting.
- Study notes: the sysfs API is the actual programming interface. Flash reads/writes are chunked at 128 bytes and require both `access` and `flash_access` to be enabled first.

## `sources/bpf-next/drivers/misc/cardreader/Kconfig`
- Purpose: Kconfig options for miscellaneous PCI/USB card-reader controller families.
- Key symbols/config: `MISC_ALCOR_PCI`, `MISC_RTSX_PCI`, and `MISC_RTSX_USB`; PCI variants select `MFD_CORE`, implying a parent controller exposing child functions.
- Dependencies/integration: PCI/USB transport split is explicit; Realtek PCI support covers many chip IDs under one symbol.
- Risks/study notes: this file tells you which families are parent/controller drivers, not the full storage protocol stack.

## `sources/bpf-next/drivers/misc/cardreader/Makefile`
- Purpose: build wiring for Alcor and Realtek card-reader controller drivers.
- Key symbols/config: `alcor_pci.o`, composite `rtsx_pci.o` from `rtsx_pcr.o` plus many chip-specific source files, and `rtsx_usb.o`.
- Dependencies/integration: Realtek PCI support is a shared core with per-chip parameter/ops files; chip objects listed here are the active subset for that core.
- Risks/study notes: the object list shows which chip files are merely per-variant configuration layers rather than standalone drivers.

## `sources/bpf-next/drivers/misc/cardreader/alcor_pci.c`
- Purpose: PCI parent/MFD driver for Alcor AU6601/AU6621/AU6625 card-reader controllers, exporting MMIO access helpers and instantiating SD/MS child devices.
- Key symbols: `pci_ids` choose a small `alcor_dev_cfg` (`dma` capability only); `alcor_write*`/`alcor_read*` are exported MMIO helpers; `alcor_pci_probe()` enables PCI, maps BAR0, disables interrupts, sets DMA mask, and calls `mfd_add_devices()` with `alcor_pci_cells`.
- Dependencies/integration: depends on `linux/alcor_pci.h` for IDs/registers/private struct, `MFD_CORE` for child registration, and child drivers named by `DRV_NAME_ALCOR_PCI_SDMMC` / `DRV_NAME_ALCOR_PCI_MS`.
- Risks: global `alcor_pci_cells` are mutated with per-device `platform_data`, which is acceptable in a single-probe sequence but not especially elegant. Resume only re-disables PCIe link states; there is no deeper reinit here.
- Study notes: this is a thin transport/container driver. Most functional behavior is delegated to child MFD devices.

## `sources/bpf-next/drivers/misc/cardreader/rtl8411.c`
- Purpose: Realtek PCR variant file for RTL8411/RTL8411B/RTL8402, supplying per-chip init, power, voltage, LED, ASPM-adjacent, and pull-control behavior through `struct pcr_ops`.
- Key symbols: `rtl8411*_fetch_vendor_settings()` decode PCI vendor config into drive strengths/ASPM; `rtl8411*_extra_init_hw()` write chip-specific setup sequences; `rtl8411_card_power_on/off()` stage BPP/LDO power; `rtl8411_do_switch_output_voltage()` selects 3.3V vs 1.8V tuning; `rtl8411_cd_deglitch()` resolves ambiguous dual-card detect.
- Dependencies/integration: integrates with shared `rtsx_pcr` core via exported init functions `rtl8411_init_params`, `rtl8411b_init_params`, `rtl8402_init_params`; uses many macros/helpers from `rtsx_pcr.h` and `linux/rtsx_pci.h`.
- Risks: many register sequences are magic-value heavy and hardware-specific. Card-detect deglitch temporarily powers hardware to disambiguate multiple detect bits. `force_power_down()` ignores its arguments.
- Study notes: compare this file with other Realtek variants to see the common pattern: populate `pcr->ops`, pull tables, caps, phases, and vendor-derived tuning.

## `sources/bpf-next/drivers/misc/cardreader/rts5209.c`
- Purpose: variant implementation for RTS5209, defining vendor-setting decode, hardware init, PHY tuning, LED/power/voltage control, and pull tables.
- Key symbols: `rts5209_fetch_vendor_settings()` extracts ASPM, MS PMOS usage, and drive strengths from PCI config; `rts5209_card_power_on/off()` handle different SD vs MS PMOS power masks; `rts5209_switch_output_voltage()` writes both drive select and PHY register `0x08`.
- Dependencies/integration: plugs into the shared Realtek PCR core via `rts5209_init_params()` and `rts5209_pcr_ops`.
- Risks: power sequencing branches on `PCR_MS_PMOS` and target card type; wrong flag decoding would alter regulator selection. `force_power_down()` is again a simple fixed register write.
- Study notes: unlike newer variants, this file has a very small feature set: no OCP hooks, no L1SS handling, no clock-conversion callback.

## `sources/bpf-next/drivers/misc/cardreader/rts5227.c`
- Purpose: variant logic for RTS5227 and RTS522A, with richer PCIe power-management, LTR, RTD3, reverse-socket handling, OCP support, and separate A-variant overrides.
- Key symbols: `rts5227_fill_driving()` maps drive-strength enums to per-signal register values; `rts5227_fetch_vendor_settings()` also decodes reverse card-detect/write-protect; `rts5227_extra_init_hw()` programs GPIO, LDO, LED, LTR/OBFF, RTD3/PME, and `PETXCFG`; `rts522a_*` overrides PHY init, voltage switching, power-down, and L1-off configuration.
- Dependencies/integration: shared Realtek core plus chip-version helpers/macros; `rts522a_init_params()` extends the base init with L1SS/LTR/OCP defaults.
- Risks: lots of conditionals on PCI PID and IC version; behavior differs materially between 5227 and 522A. Some register writes in `rts522a_extra_init_hw()` ignore return codes.
- Study notes: this file is a good template for how Realtek split “base variant” and “close derivative with overrides” without duplicating every operation.

## `sources/bpf-next/drivers/misc/cardreader/rts5228.c`
- Purpose: variant implementation for RTS5228, adding chip-specific power rails, clock switching, ASPM control, OCP handling, and SD sample/push timing setup.
- Key symbols: `rts5228_fill_driving()` writes per-signal drive registers directly; `rts5228_card_power_on/off()` manipulate dedicated LDO/DV3318 registers and SD init state; `rts5228_switch_output_voltage()` toggles PHY tune plus SD pad 1.8V mode; `rts5228_pci_switch_clock()` is a substantive SSC/divider algorithm for target SD clocks.
- Dependencies/integration: uses `rts5228.h` register definitions and plugs into shared `rtsx_pcr` via `rts5228_pcr_ops`/`rts5228_init_params()`.
- Risks: clock-switch math is easy to get wrong and depends on optional `conv_clk_and_div_n`; OCP processing forcibly powers cards off on fault. ASPM enable/disable manipulates both PCIe capability bits and controller registers, so sequencing matters.
- Study notes: this file contains the deepest timing logic in this subset. `rts5228_pci_switch_clock()` is the main place to study if clock generation/SSC behavior matters.

## `sources/bpf-next/drivers/misc/cardreader/rts5228.h`
- Purpose: chip-specific register and bitfield definitions for RTS5228 plus the clock-switch function prototype.
- Key symbols/config: autoload, LDO, DV3318, OCP, SSC-depth, and PME-force-control register addresses/macros; `rts5228_pci_switch_clock()` declaration.
- Dependencies/integration: consumed by `rts5228.c`; many macros encode analog/power settings and are not generic across Realtek chips.
- Risks/study notes: heavy concentration of magic register constants; useful as the hardware map for interpreting `rts5228.c` writes.

## `sources/bpf-next/drivers/misc/cardreader/rts5229.c`
- Purpose: variant implementation for RTS5229, structurally similar to RTS5209 but with different vendor decoding, pull tables, and tuning defaults.
- Key symbols: `rts5229_fetch_vendor_settings()` maps vendor config through `map_sd_drive`; `rts5229_extra_init_hw()` sets GPIO/LDO/LED/drive defaults; `rts5229_switch_output_voltage()` updates both drive selection and PHY register `0x08`; `rts5229_init_params()` picks different SD pull tables for IC version C.
- Dependencies/integration: another `rtsx_pcr` ops provider via `rts5229_pcr_ops`.
- Risks: variant-specific table switch on `IC_VER_C` changes SD pull behavior, so misdetected chip revision would affect electrical defaults. No explicit OCP or advanced PM hooks in this file.
- Study notes: compare with `rts5209.c` to see the evolution toward mapped drive enums and version-specific pull tables.

## `sources/bpf-next/drivers/misc/cardreader/rts5249.c`
- Purpose: shared base for RTS5249 plus extended support for RTS524A/RTS525A, including vendor setting decode, efuse/autoload handling, PHY optimization, power management, voltage switching, and per-derivative ops.
- Key symbols: `rtsx_base_fetch_vendor_settings()` is reused across variants; `rts5249_extra_init_hw()` optionally copies efuse/autoload content for A-family chips and programs common setup; `rts5249_optimize_phy()` is a long PHY bring-up sequence; `rts524a_*` and `rts525a_*` override PHY access, extra init, power/voltage control, and L1-off behavior.
- Dependencies/integration: large integration point with shared `rtsx_pcr` core, many PHY/register helpers, and chip-ID/version checks through macros like `CHK_PCI_PID`.
- Risks: efuse/autoload save paths are intricate, timing-sensitive, and full of raw register traffic. Several helper functions ignore intermediate errors. Variant branching is dense and easy to misread.
- Study notes: this file is effectively a mini-family tree. Start with `rts5249_init_params()`, then read the A/525A overrides to see what changes for later silicon.

## `sources/bpf-next/drivers/misc/cardreader/rts5260.c`
- Purpose: variant implementation for RTS5260 with dedicated DVCC/DVIO/OCP handling, power-saving policy, SD power sequencing, and Realtek ops hooks.
- Key symbols: `rts5260_fill_driving()` per-voltage drive table; `rts5260_card_power_on/off()` manage VDD/LDO and SD init/reset state; `rts5260_init_ocp()` plus `enable/disable/get/clear/process_ocp()` implement over-current protection; `rts5260_pwr_saving_setting()` and `rts5260_extra_init_hw()` program L1/L1SS-style retention and PM behavior.
- Dependencies/integration: uses `rts5260.h` register definitions and shared `rtsx_pcr` abstractions; `rts5260_init_params()` wires in ops, caps, pull tables, PM defaults, and OCP thresholds.
- Risks: many operations directly write power-management and retention registers with no rollback. OCP logic monitors two status domains (`ocp_stat`, `ocp_stat2`) and hard-powers cards off on fault. Some helpers return errors, others are fire-and-forget.
- Study notes: this file emphasizes power integrity and low-power behavior more than older variants. Read it alongside `rts5260.h` to decode the register intent.

## `sources/bpf-next/drivers/misc/cardreader/rts5260.h`
- Purpose: RTS5260-specific register/bit definitions for DVCC/DVIO/DV331812 power and OCP control.
- Key symbols/config: `RTS5260_DVCC_CTRL`, `RTS5260_DVIO_CTRL`, `RTS5260_DV331812_CFG`, plus threshold enumerations such as `RTS5260_DVCC_OCP_THD_970` and `RTS5260_DV331812_OCP_THD_270`.
- Dependencies/integration: consumed by `rts5260.c` for power sequencing and OCP configuration.
- Risks/study notes: small but essential; without it, most RTS5260 power-register writes are opaque.
