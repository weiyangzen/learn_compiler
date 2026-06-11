## `sources/bpf-next/drivers/nvme/target/trace.c`
Purpose: stringifies NVMe target request fields for tracepoints, turning raw `cdw10`/fabric-specific payload bytes into readable trace text.

Important symbols: `nvmet_trace_parse_admin_cmd()`, `nvmet_trace_parse_nvm_cmd()`, and `nvmet_trace_parse_fabrics_cmd()` are the main dispatchers; helpers decode specific opcodes like identify/features/read-write/zone mgmt/reservations/auth. All helpers use `get_unaligned_le*()` plus `trace_seq_printf()` and terminate with `trace_seq_putc(p, 0)`.

Dependencies/integration: depends on `trace.h`, kernel trace infrastructure, NVMe opcode constants, and unaligned little-endian accessors. It is consumed by the `TP_printk()` logic in `trace.h`.

Risks/study notes: parser coverage is selective, so unknown opcodes fall back to hex dumping via `nvmet_trace_common()`/`nvmet_trace_fabrics_common()`. Formatting is trace-only, but any field misdecode here directly degrades observability. Zone/reservation helpers embed spec tables locally; updating for new opcodes requires keeping those mappings current.

## `sources/bpf-next/drivers/nvme/target/trace.h`
Purpose: declares and defines NVMe target trace events and formatting glue.

Important symbols: `parse_nvme_cmd()` macro routes admin vs NVM vs fabrics based on `opcode` and `qid`; `nvmet_req_init`, `nvmet_req_complete`, and `nvmet_async_event` are the exported trace events. Inline helpers `nvmet_req_to_ctrl_id()` and `__assign_req_name()` derive trace context from `struct nvmet_req`.

Dependencies/integration: pulls in `<linux/nvme.h>`, tracepoint APIs, `nvmet.h`, and the parsers from `trace.c`. `TRACE_INCLUDE_FILE trace` plus `<trace/define_trace.h>` make this a normal Linux tracepoint definition header.

Risks/study notes: `TP_fast_assign` dereferences `req->sq` for `qid` in `nvmet_req_init`, so callers must only trace fully initialized requests. Controller ID printing intentionally emits `_` before admin-queue connect finishes; that limitation is documented in-place.

## `sources/bpf-next/drivers/nvme/target/zns.c`
Purpose: implements NVMe Zoned Namespace target behavior on top of zoned block devices.

Important symbols: `nvmet_bdev_zns_enable()` validates whether a backing block device can expose ZNS; identify handlers fill `nvme_id_ctrl_zns`/`nvme_id_ns_zns`; zone management receive/send paths run through workqueue-backed handlers; `nvmet_bdev_execute_zone_append()` builds and submits a `REQ_OP_ZONE_APPEND` bio; `nvmet_bdev_zns_parse_io_cmd()` installs ZNS-specific executors.

Dependencies/integration: depends heavily on block zoned APIs (`blkdev_report_zones()`, `blkdev_zone_mgmt()`, `bdev_*zone*()`), NVMe target helpers from `nvmet.h`, and async completion via `zbd_wq`. It is the ZNS specialization layer below generic nvmet I/O parsing.

Risks/study notes: many paths complete asynchronously, so request lifetime and SGL ownership matter. Validation is strict about SLBA alignment, zone state filters, and buffer sizing. `select_all` management sometimes emulates all-zone ops with a bitmap + per-zone bios, which is more expensive than native controller support.

## `sources/bpf-next/drivers/nvmem/Kconfig`
Purpose: top-level Kconfig menu for the NVMEM framework, its sysfs interface, layout support, and concrete provider drivers.

Important configuration: `menuconfig NVMEM` gates the subsystem; `NVMEM_SYSFS` enables `/sys/bus/nvmem/devices/*/nvmem`; `source "drivers/nvmem/layouts/Kconfig"` pulls layout parsers. Every provider gets its own `config NVMEM_*` with architecture, bus, or firmware dependencies.

Dependencies/integration: used by kbuild and by `drivers/nvmem/Makefile` to decide which providers/layouts compile. Some entries `select` helper subsystems like `REGMAP_MMIO`, `QCOM_SCM`, or `NVMEM_LAYOUT_U_BOOT_ENV`.

Risks/study notes: a few providers default on when parent platform symbols are enabled; many are `COMPILE_TEST`-friendly. This file is the authoritative map of which backends are read-only vs writable only by implication from their help text, not from code.

## `sources/bpf-next/drivers/nvmem/Makefile`
Purpose: kbuild manifest for the NVMEM core, layout bus, and all concrete NVMEM provider objects.

Important symbols/configuration: `obj-$(CONFIG_NVMEM) += nvmem_core.o` builds `core.o`; `obj-$(CONFIG_NVMEM_LAYOUTS) += nvmem_layouts.o` builds `layouts.o`; per-driver `obj-$(CONFIG_...)` lines map Kconfig symbols to object names.

Dependencies/integration: tightly paired with `Kconfig`; also delegates layout subdirectory build with `obj-y += layouts/`.

Risks/study notes: some module/object names differ from source filenames (`apple_nvmem_spmi.o`, `nvmem_qcom-spmi-sdam.o`), which matters when tracing module names or linking expectations.

## `sources/bpf-next/drivers/nvmem/an8855-efuse.c`
Purpose: exposes Airoha AN8855 switch eFuses through the generic NVMEM provider API.

Important symbols: `an8855_efuse_read()` performs `regmap_bulk_read()` from `AN8855_EFUSE_DATA0 + offset`; `an8855_efuse_probe()` registers a 50-word, 32-bit-stride NVMEM device named `an8855-efuse`.

Dependencies/integration: depends on parent MFD/device already exporting a `regmap`; integrates purely as an NVMEM provider with no custom cells/layout logic.

Risks/study notes: provider assumes aligned 32-bit accesses because `stride`/`word_size` are `sizeof(u32)` and read count is `bytes / sizeof(u32)`. If consumers request unaligned sizes, enforcement comes from the core.

## `sources/bpf-next/drivers/nvmem/apple-efuses.c`
Purpose: simple read-only MMIO-backed Apple SoC eFuse provider.

Important symbols: `apple_efuses_read()` loops in 32-bit chunks with `readl_relaxed`; probe maps one resource, sets `add_legacy_fixed_of_cells = true`, `root_only = true`, and names the device `apple_efuses_nvmem`.

Dependencies/integration: integrates with DT-described fixed cells under the provider node via the legacy cell import path in `core.c`.

Risks/study notes: read helper only handles whole `u32` chunks; correctness relies on NVMEM core alignment/size rules. No explicit bounds checking beyond registered resource size.

## `sources/bpf-next/drivers/nvmem/apple-spmi-nvmem.c`
Purpose: exposes a 64KB SPMI address space as byte-addressable NVMEM on Apple PMICs.

Important symbols: static `apple_spmi_regmap_config` sets 16-bit register addresses and 8-bit values; probe uses `devm_regmap_init_spmi_ext()`, then wires `regmap_bulk_read`/`regmap_bulk_write` directly into `nvmem_config`.

Dependencies/integration: requires SPMI plus regmap support; it is a read-write provider named `spmi_nvmem`.

Risks/study notes: `reg_read`/`reg_write` are cast function pointers to regmap helpers, so ABI expectations must match `nvmem_reg_*_t`. Size is fixed to `0xffff`, exposing the whole extended register range whether or not all offsets are meaningful.

## `sources/bpf-next/drivers/nvmem/bcm-ocotp.c`
Purpose: Broadcom OTP controller driver supporting both reads and programming.

Important symbols: low-level command helpers (`set_command`, `set_cpu_address`, `poll_cpu_status`, `enable_ocotp_program`), `bcm_otpc_read()`, and `bcm_otpc_write()`. `otpc_map` / `otpc_map_v2` abstract different row widths and data register layouts.

Dependencies/integration: MMIO-backed platform driver with OF/ACPI match; registers writable NVMEM named `bcm-ocotp`. Reads size from `brcm,ocotp-size` device property.

Risks/study notes: mutable global `bcm_otpc_nvmem_config` is patched in probe, which is standard in old kernel code but not re-entrant-friendly conceptually. Write path does not try to recover if programming enable/disable partially fails; OTP writes are irreversible and row-structured.

## `sources/bpf-next/drivers/nvmem/brcm_nvram.c`
Purpose: maps Broadcom firmware NVRAM blobs as an NVMEM device and auto-discovers variable cells.

Important symbols: `brcm_nvram_copy_data()` snapshots the mapped region, trims padding, and initializes legacy bcm47xx parsing; `brcm_nvram_parse()` validates magic/length; `brcm_nvram_add_cells()` walks `key=value` strings to create dynamic `nvmem_cell_info` entries, with MAC-address post-processing.

Dependencies/integration: MMIO platform driver, NVMEM provider/consumer APIs, OF child lookup for per-cell DT nodes, and Broadcom legacy helper `bcm47xx_nvram_init_from_iomem()`.

Risks/study notes: parser temporarily mutates the copied buffer to inject NUL terminators. Device size and NVRAM-reported length are validated, but malformed variable tables can still truncate discovery early. Reads beyond parsed data are padded with the trailing byte value.

## `sources/bpf-next/drivers/nvmem/core.c`
Purpose: main NVMEM framework implementation for provider registration, sysfs exposure, cell discovery, cell read/write helpers, lookup tables, layout hookup, and provider/device lifetime.

Important symbols: `struct nvmem_cell_entry` is the internal cell record; `nvmem_register()` / `devm_nvmem_register()` create providers; `nvmem_cell_get()` / `nvmem_cell_read()` / `nvmem_cell_write()` are core consumer APIs; `nvmem_access_with_keepouts()` implements masked keepout handling; OF paths import cells from provider DT or fixed layouts; sysfs code creates `/sys/bus/nvmem/devices/.../nvmem` plus optional cell binattrs.

Dependencies/integration: depends on `internals.h`, device model, OF, GPIO write-protect, notifier chains, layout bus helpers, and the NVMEM public headers. It is the subsystem center every provider in this manifest registers into.

Risks/study notes: keepout regions must be sorted/aligned or registration fails. Bitfield cells are handled by in-place shift/mask logic, with separate read and write preparation paths; those are subtle and worth careful study for off-by-one/endianness behavior. `force_ro` sysfs can flip runtime writability only when a provider exposes `.reg_write`.

## `sources/bpf-next/drivers/nvmem/imx-iim.c`
Purpose: read-only NVMEM provider for older i.MX IIM eFuse hardware.

Important symbols: `imx_iim_read()` enables the clock, then reads one byte at a time from banked 32-byte regions using `IIM_BANK_BASE(bank) + reg * 4`; `imx_iim_drvdata` variants define total register counts per SoC.

Dependencies/integration: MMIO + clock-backed platform driver with OF match data. Registers a byte-addressable read-only provider named `imx-iim`.

Risks/study notes: per-byte reads access 32-bit spaced registers, so the physical register model is sparse. Clock enable/disable is done per read call, which is simple but can be expensive.

## `sources/bpf-next/drivers/nvmem/imx-ocotp-ele.c`
Purpose: read-only i.MX9 OCOTP/ELE fuse provider with per-word fuse-type filtering.

Important symbols: `ocotp_devtype_data` embeds fuse-region maps; `imx_ocotp_fuse_type()` classifies words as FSB/ELE/ECC/invalid; `imx_ocotp_reg_read()` zero-fills ELE or invalid regions and masks ECC words to 16 bits; `imx_ocotp_fixup_dt_cell_info()` rounds cell raw length to 4 bytes and installs MAC-address byte-swapping post-processing.

Dependencies/integration: MMIO-backed provider with `add_legacy_fixed_of_cells = true`, using DT match data for region maps and total size.

Risks/study notes: reads allocate a temporary rounded buffer to honor sub-word offsets. The provider intentionally hides ELE-owned words by returning zero, so consumers must not assume physical fuse visibility equals logical visibility.

## `sources/bpf-next/drivers/nvmem/imx-ocotp-scu.c`
Purpose: i.MX8 SCU-mediated OCOTP provider using SCFW RPC for reads and SIP SMC for writes.

Important symbols: region tables mark ECC and hole areas; `imx_sc_misc_otp_fuse_read()` performs RPC reads; `imx_scu_ocotp_read()` zero-fills holes; `imx_scu_ocotp_write()` only permits one 32-bit word at a time, rejects holes, and protects ECC words from being programmed twice.

Dependencies/integration: depends on `imx_scu_get_handle()`, SCU RPC ABI, ARM SMC, and DT match data. Registers a writable NVMEM named `imx-scu-ocotp`.

Risks/study notes: global `scu_ocotp_mutex` serializes all devices. `stride = 1` with `word_size = 4` means NVMEM core may allow byte-offset addressing for reads while writes enforce 4-byte transactions locally. Write return path passes through raw `res.a0` status.

## `sources/bpf-next/drivers/nvmem/imx-ocotp.c`
Purpose: full-featured i.MX6/i.MX7/i.MX8M OCOTP provider with read and fuse-program support.

Important symbols: `ocotp_params` captures SoC register geometry and timing programming strategy; `imx_ocotp_read()` handles read-locked `0xBADABADA` values and clears controller error flags; `imx_ocotp_write()` performs timing setup, unlock sequencing, banked/non-banked data writes, and post-write shadow reload; `imx_ocotp_fixup_dt_cell_info()` aligns DT cells and installs MAC post-processing.

Dependencies/integration: MMIO + clock-backed provider with per-compatible parameters. Registers `imx-ocotp` and imports legacy fixed cells.

Risks/study notes: write flow is hardware-sensitive and irreversible; timing depends on `clk_get_rate()`. Shared global `imx_ocotp_nvmem_config` is mutated in probe. Read/write paths are serialized by `ocotp_mutex`.

## `sources/bpf-next/drivers/nvmem/internals.h`
Purpose: internal subsystem header defining `struct nvmem_device` and layout helper interfaces.

Important symbols: `struct nvmem_device` stores provider callbacks, sysfs state, layout pointer, keepouts, fixup hook, and ownership/lifetime state. OF-only declarations expose `nvmem_layout_bus_register()`, `nvmem_populate_layout()`, and `nvmem_destroy_layout()` with stubbed no-OF fallbacks.

Dependencies/integration: included by `core.c` and `layouts.c`; not public ABI.

Risks/study notes: this is the authoritative map of which provider fields the core actually tracks. Useful when reading `nvmem_register()` because public `nvmem_config` data is copied into this struct.

## `sources/bpf-next/drivers/nvmem/jz4780-efuse.c`
Purpose: read-only JZ4780 eFuse provider using regmap and hardware read strobes.

Important symbols: `jz4780_efuse_read()` reads in fixed 32-byte windows by programming control register address/length and polling `EFUSTATE_RD_DONE`; probe computes timing fields `rd_adj` and `rd_strobe` from the efuse clock and programs `JZ_EFUCFG`.

Dependencies/integration: MMIO via regmap, clock handling, OF platform driver, NVMEM registration with byte stride.

Risks/study notes: the driver keeps the clock enabled for device lifetime via a managed action, not per read. Read granularity is internally chunked to 32 bytes to match hardware and simplify the implementation.

## `sources/bpf-next/drivers/nvmem/lan9662-otpc.c`
Purpose: byte-addressable OTP controller driver for Microchip LAN9662, supporting read and one-way write semantics.

Important symbols: power/control helpers (`lan9662_otp_power`, `lan9662_otp_execute`, `lan9662_otp_set_address`), per-byte `lan9662_otp_read_byte()`/`write_byte()`, and top-level `lan9662_otp_read()`/`write()`. Writes OR new data with existing fuse state, matching OTP behavior.

Dependencies/integration: MMIO platform driver exposing `lan9662-otp` as a writable NVMEM device.

Risks/study notes: loops power the OTP block for each high-level access. Errors distinguish prohibited reads/writes from generic controller failure. Byte-wise programming can be slow, but simplifies partial updates.

## `sources/bpf-next/drivers/nvmem/layerscape-sfp.c`
Purpose: read-only Layerscape SFP eFuse provider using regmap MMIO and endian-aware access.

Important symbols: `layerscape_sfp_read()` bulk-reads from `LAYERSCAPE_SFP_OTP_OFFSET`; SoC data selects total size and `REGMAP_ENDIAN_BIG` vs `REGMAP_ENDIAN_LITTLE`.

Dependencies/integration: OF platform driver, regmap, NVMEM provider named `fsl-sfp`.

Risks/study notes: assumes 32-bit aligned accesses (`word_size = stride = 4`). Endianness is platform-specific and driven entirely by match data.

## `sources/bpf-next/drivers/nvmem/layouts.c`
Purpose: implements the dedicated `nvmem-layout` bus and device lifecycle that lets parsers attach to provider-local `nvmem-layout` DT nodes.

Important symbols: `nvmem_layout_bus_type`, `__nvmem_layout_driver_register()`, `nvmem_layout_create_device()`, `of_nvmem_layout_get_container()`, `nvmem_populate_layout()`, and `nvmem_destroy_layout()`.

Dependencies/integration: called from `core.c` during provider registration. Layout drivers in `layouts/` bind against the synthetic layout device rather than the original provider.

Risks/study notes: only one layout device is populated per provider; `fixed-layout` is explicitly skipped because `core.c` parses it directly. OF populated flags are set/cleared manually, so teardown symmetry matters.

## `sources/bpf-next/drivers/nvmem/layouts/Kconfig`
Purpose: Kconfig submenu for pluggable NVMEM layout parsers.

Important configuration: `NVMEM_LAYOUTS` depends on `OF`; concrete parsers are `NVMEM_LAYOUT_SL28_VPD`, `NVMEM_LAYOUT_ONIE_TLV`, and `NVMEM_LAYOUT_U_BOOT_ENV`.

Dependencies/integration: selected by top-level `drivers/nvmem/Kconfig` and compiled by `layouts/Makefile`.

Risks/study notes: this governs parser availability only; providers can still expose fixed-layout cells without these modules because fixed-layout is handled in `core.c`.

## `sources/bpf-next/drivers/nvmem/layouts/Makefile`
Purpose: builds the enabled layout parser objects.

Important symbols/configuration: each `obj-$(CONFIG_NVMEM_LAYOUT_...)` maps to one parser object: `sl28vpd.o`, `onie-tlv.o`, and `u-boot-env.o`.

Dependencies/integration: subordinate to the top-level NVMEM Makefile.

Risks/study notes: small but useful for module naming and dependency tracing.

## `sources/bpf-next/drivers/nvmem/layouts/onie-tlv.c`
Purpose: layout parser for ONIE TLV EEPROM/NVMEM tables that validates header/CRC and creates named cells.

Important symbols: `onie_tlv_hdr` / `onie_tlv`; `onie_tlv_cell_name()` maps type codes to stable cell names; `onie_tlv_crc_is_valid()` checks the JAMCRC field; `onie_tlv_add_cells()` creates dynamic `nvmem_cell_info` entries, with MAC-address post-processing via `eth_addr_add()` for indexed reads.

Dependencies/integration: runs as an `nvmem_layout_driver`, consuming raw bytes through `nvmem_device_read()` and registering cells back into the provider with `nvmem_add_one_cell()`.

Risks/study notes: unknown TLV types are skipped, not fatal. The parser trusts declared `len` once bounds-checked against the overall table. CRC validation is mandatory before cell creation.

## `sources/bpf-next/drivers/nvmem/layouts/sl28vpd.c`
Purpose: fixed-format parser for Kontron SL28 VPD data.

Important symbols: packed `sl28vpd_v1` structure, `sl28vpd_v1_check_crc()` using CRC8 polynomial `0x07`, static cell table for `serial-number` and `base-mac-address`, and `sl28vpd_mac_address_pp()` for indexed MAC derivation.

Dependencies/integration: layout driver reading from generic NVMEM, validating magic/version/CRC, then adding known cells.

Risks/study notes: only version `1` is supported. MAC post-processing rejects invalid base addresses. Since cells are static, malformed data causes outright failure rather than partial parsing.

## `sources/bpf-next/drivers/nvmem/layouts/u-boot-env.c`
Purpose: parses U-Boot environment blobs in single, redundant, or Broadcom-wrapped formats and exports variables as NVMEM cells.

Important symbols: packed image structs define CRC/data offsets per format; `u_boot_env_parse()` reads the whole device or `env-size`, validates CRC32, then calls `u_boot_env_parse_cells()` to split `key=value` strings. `ethaddr` gets MAC-address post-processing.

Dependencies/integration: shared parser is exported with `u_boot_env_parse()`, and the layout-driver probe selects format via OF match data.

Risks/study notes: parser NUL-terminates the last byte of the buffer before walking variables. It does not validate every variable shape beyond finding `'='`. Different wire formats only change header offsets, not the variable parsing model.

## `sources/bpf-next/drivers/nvmem/layouts/u-boot-env.h`
Purpose: tiny internal header sharing U-Boot environment format enum and parser prototype.

Important symbols: `enum u_boot_env_format` and `u_boot_env_parse()` declaration.

Dependencies/integration: included by `u-boot-env.c`; not a public subsystem header.

Risks/study notes: useful mainly as the parser’s stable internal contract.

## `sources/bpf-next/drivers/nvmem/lpc18xx_eeprom.c`
Purpose: read-write EEPROM-backed NVMEM provider for LPC18xx/LPC43xx.

Important symbols: register helpers, `lpc18xx_eeprom_busywait_until_prog()`, read and gather-write callbacks, and probe-time hardware setup for clock divider, auto-program mode, and power state. The last page is reserved and blocked from writes.

Dependencies/integration: requires separate `reg` and `mem` resources, an EEPROM clock, and reset control. Registers a 32-bit aligned NVMEM device.

Risks/study notes: write path programs one word at a time and waits after each write, so throughput is low. Power-up/down is done for every high-level read/write call. Reserved final page protection is enforced in software only.

## `sources/bpf-next/drivers/nvmem/lpc18xx_otp.c`
Purpose: simple read-only LPC18xx/43xx OTP provider over a small fixed MMIO window.

Important symbols: constants define 4 banks × 4 words; `lpc18xx_otp_read()` returns 32-bit words from the mapped base; probe registers `lpc18xx-otp`.

Dependencies/integration: straightforward OF platform driver with no clock/reset handling and no cell/layout logic.

Risks/study notes: bounds logic uses word counts derived from `bytes >> 2`; consumers are expected to obey the 4-byte stride/word-size contract.

## `sources/bpf-next/drivers/nvmem/max77759-nvmem.c`
Purpose: exposes MAX77759 PMIC user storage through the MAXQ command protocol as an EEPROM-like NVMEM device.

Important symbols: `MAX77759_NVMEM_SIZE` is derived from opcode packet limits minus the 3-byte command header; `max77759_nvmem_reg_read()` and `_write()` build MAXQ command/response buffers and verify echoed protocol headers/payloads.

Dependencies/integration: depends on the parent MFD driver exporting `struct max77759` and `max77759_maxq_command()`. Registers `NVMEM_TYPE_EEPROM` with `ignore_wp = true`.

Risks/study notes: protocol validation is strict `memcmp()` against echoed bytes, so any firmware-side framing change breaks access. Capacity is bounded by transport framing, not by a separate storage geometry register.

## `sources/bpf-next/drivers/nvmem/meson-efuse.c`
Purpose: secure-monitor-backed Meson GX eFuse provider.

Important symbols: `meson_efuse_read()` / `_write()` dispatch to `meson_sm_call_read()` / `_write()` using `SM_EFUSE_READ` and `SM_EFUSE_WRITE`; probe queries maximum user size from secure monitor and registers a byte-addressable provider.

Dependencies/integration: requires a `secure-monitor` phandle, Meson SM firmware handle, and enabled efuse gate clock.

Risks/study notes: all actual access semantics live in firmware; kernel side mainly marshals requests. The provider is writable when firmware supports it, so policy is external.

## `sources/bpf-next/drivers/nvmem/meson-mx-efuse.c`
Purpose: read-only Meson6/Meson8/Meson8b eFuse provider using direct controller programming.

Important symbols: `meson_mx_efuse_hw_enable()` powers up hardware and disables encryption, `meson_mx_efuse_read_addr()` performs one addressed read with polling, and `meson_mx_efuse_read()` iterates over `word_size`-sized elements. Match data changes both provider name and access granularity.

Dependencies/integration: MMIO + core clock-backed OF platform driver; imports legacy fixed OF cells.

Risks/study notes: hardware word size differs by SoC (`1` vs `4`), which affects address computation and consumer alignment expectations. Driver always exposes `SZ_512` bytes regardless of SoC variant.

## `sources/bpf-next/drivers/nvmem/microchip-otpc.c`
Purpose: read-only packetized OTP provider for Microchip SAMA7G5 OTPC.

Important symbols: `mchp_otpc_prepare_read()` loads an address and waits for the packet buffer; `mchp_otpc_init_packets_list()` scans headers at probe time to discover packet offsets and total logical size; `mchp_otpc_read()` interprets the NVMEM offset as a packet ID scaled by stride and then streams header/payload words.

Dependencies/integration: MMIO platform driver, NVMEM provider with `word_size = stride = 4`, and legacy fixed cell import.

Risks/study notes: the exported address model is unusual: offsets are packet identifiers, not a linear byte mapping of physical OTP. Consumers must understand the packet framing or reads will appear strange. Packet discovery stops when payload size becomes zero.

## `sources/bpf-next/drivers/nvmem/mtk-efuse.c`
Purpose: byte-addressable MediaTek efuse provider with optional DT cell post-processing.

Important symbols: `mtk_reg_read()` does raw byte MMIO reads; `mtk_efuse_fixup_dt_cell_info()` installs `mtk_efuse_gpu_speedbin_pp()` for narrow `gpu-speedbin*` cells so a raw value `0..7` becomes a bitmask. Probe also registers a separate `mtk-socinfo` platform device.

Dependencies/integration: OF platform driver, legacy fixed OF cells, optional match-data-driven post-processing.

Risks/study notes: side-effect registration of `mtk-socinfo` is integration-specific and independent of NVMEM itself. Post-processing is name-based and partial-string matched, so DT cell naming matters.

## `sources/bpf-next/drivers/nvmem/mxs-ocotp.c`
Purpose: read-only MXS/i.MX23/i.MX28 OCOTP provider.

Important symbols: `mxs_ocotp_wait()` polls controller busy/error bits; `mxs_ocotp_read()` opens banks for read, delays briefly, returns real values only from data registers at 16-byte strides, and zeros non-data offsets.

Dependencies/integration: MMIO + clock-backed platform driver with SoC-specific total sizes. Registers `mxs-ocotp` with `stride = 16`, `word_size = 4`.

Risks/study notes: logical NVMEM space includes holes that read as zero because only every 16-byte slot is data-bearing. Clock is prepared once at probe and enabled per access.

## `sources/bpf-next/drivers/nvmem/nintendo-otp.c`
Purpose: read-only OTP provider for Nintendo Wii and Wii U.

Important symbols: `nintendo_otp_reg_read()` converts byte offsets to bank/address commands, writes big-endian `OTP_READ | bank | addr` to `HW_OTPCMD`, and reads 32-bit big-endian data. Match data selects provider name and number of banks.

Dependencies/integration: OF platform driver, MMIO accessors, root-only NVMEM provider.

Risks/study notes: controller protocol is banked and command-driven, not linear MMIO data. Endianness is explicitly big-endian on both command and data paths.

## `sources/bpf-next/drivers/nvmem/qcom-spmi-sdam.c`
Purpose: read-write NVMEM provider for Qualcomm SPMI Shared Direct Access Memory.

Important symbols: `sdam_is_valid()` constrains accesses to the shared memory window or trigger registers; `sdam_is_ro()` blocks writes spanning metadata registers; `sdam_read()` / `_write()` map provider offsets through a parent regmap with a DT-provided base.

Dependencies/integration: platform child under a regmap-capable parent, legacy fixed OF cells, byte-stride provider named `spmi_sdam`.

Risks/study notes: logical offsets are SDAM-local, not raw parent-regmap offsets. Write protection is software-enforced for a small read-only register set. Reported size comes from on-chip `SDAM_SIZE` multiplied by 32.

## `sources/bpf-next/drivers/nvmem/qfprom.c`
Purpose: Qualcomm QFPROM provider supporting corrected-data reads, optional raw reads, keepout masking, DT cell alignment fixups, and controlled fuse blowing on supported SoCs.

Important symbols: `qfprom_reg_read()` chooses corrected vs raw window depending on module parameter `read_raw_data`; `qfprom_fixup_dt_cell_info()` aligns DT cells to 32-bit words and adjusts bit offsets; `qfprom_reg_write()` enables high-voltage/clock/power-domain state, writes whole words only, and polls blow status. SoC-compatible data supplies keepout regions, while QFPROM hardware version selects blow timing/voltage parameters.

Dependencies/integration: MMIO resources for corrected/raw/config/security spaces, optional regulator and clock, runtime PM, genpd performance state, and the NVMEM core keepout facility.

Risks/study notes: write support is only enabled when all required resources exist and the detected QFPROM version has known blow parameters. Keepouts hide sensitive ranges at the core level. Reading allows byte requests, writing enforces 4-byte alignment and size locally.

## `sources/bpf-next/drivers/nvmem/qnap-mcu-eeprom.c`
Purpose: read-only EEPROM provider that proxies requests through a QNAP MCU command interface.

Important symbols: `qnap_mcu_eeprom_read_block()` sends command `{ 0xf7, 0xa1, offset, bytes }`, verifies the echoed header, and copies the returned data; top-level `qnap_mcu_eeprom_read()` chunks reads into 32-byte blocks. Probe binds as a platform child and reuses the parent OF node.

Dependencies/integration: depends on parent `qnap_mcu_exec()` transport and registers an `NVMEM_TYPE_EEPROM` device.

Risks/study notes: command protocol is strict and block-oriented. Maximum visible size is hard-coded to 256 bytes from empirical testing, not queried dynamically.

## `sources/bpf-next/drivers/nvmem/qoriq-efuse.c`
Purpose: minimal read-only NXP QorIQ SFP reader.

Important symbols: `qoriq_efuse_read()` uses `__ioread32_copy()` over a 32-bit aligned MMIO region; probe sets `root_only = true` and auto-sized NVMEM registration.

Dependencies/integration: OF platform driver for `fsl,t1023-sfp`, simple NVMEM provider with no cells/layout logic.

Risks/study notes: trailing non-word bytes are ignored by design because the core stride is 4. Very small implementation; all semantics come from the MMIO mapping and consumer-side interpretation.
