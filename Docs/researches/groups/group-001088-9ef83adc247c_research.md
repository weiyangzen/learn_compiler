## `sources/bpf-next/drivers/char/tpm/Kconfig`
- Top-level menu `TCG_TPM` gates the TPM subsystem, requires `HAS_IOMEM`, implies `SECURITYFS`, and selects core crypto/hash metadata support; this is the configuration root for all TPM char drivers in this subset.
- `TCG_TPM2_HMAC` enables TPM2 request/response integrity and bus encryption, pulling in ECDH, AES-CFB, SHA-256, and crypto utility libraries; it materially changes the security model and runtime overhead of TPM2 traffic.
- `HW_RANDOM_TPM` exposes TPM RNG via `hwrng`, with a careful `depends on` expression preventing illegal built-in/module combinations.
- Transport and vendor options split into reusable cores (`TCG_TIS_CORE`, `TCG_TIS`, `TCG_CRB`) and bus/vendor frontends (`SPI`, `I2C`, `CR50`, `ATMEL`, `INFINEON`, `XEN`, `SVSM`, `FTP M TEE`, `LOONGSON`, etc.); `source "drivers/char/tpm/st33zp24/Kconfig"` pulls in ST33-specific transport configs.
- Risk/study note: feature coverage and binary composition are heavily Kconfig-driven; event log access depends on platform firmware support (`ACPI`, `EFI`, `OF`), and disabling ACPI removes BIOS event log availability per the help text.

## `sources/bpf-next/drivers/char/tpm/Makefile`
- Builds the common TPM core as `tpm.o` from chip lifecycle, char-dev, protocol, eventlog, sysfs, buffer, and TPM2 space/session objects.
- Conditional object lists mirror Kconfig: ACPI adds `tpm_ppi.o` and `eventlog/acpi.o`; EFI/OF add eventlog backends; each transport/vendor driver is separately linked behind its config symbol.
- `tpm_tis_spi` is a composite object with optional `tpm_tis_spi_cr50.o`; ST33ZP24 is delegated to its own subdirectory.
- Integration role: this file defines the internal linkage boundary between generic TPM logic and bus/vendor transport modules.
- Risk/study note: object inclusion changes subsystem behavior materially; when tracing a symbol, verify whether its object is conditionally linked or always part of `tpm.o`.

## `sources/bpf-next/drivers/char/tpm/eventlog/acpi.c`
- Implements ACPI-backed firmware event log loading for `tpm_bios_log_setup()`, supporting both TPM1.2/TCPA and TPM2/TPM2-table formats.
- Key symbols: local `struct acpi_tcpa`, `tpm_is_tpm2_log()`, `tpm_read_log_acpi()`, and cleanup helper `tpm_bios_log_free()`.
- Dependencies: ACPI table lookup (`acpi_get_table()`), I/O memory mapping (`acpi_os_map_iomem()`), firmware log structures from `linux/tpm_eventlog.h`, and `struct tpm_chip` state from `tpm.h`.
- Integration role: first eventlog backend tried by `eventlog/common.c`; successful reads populate `chip->log.bios_event_log` and register a devm cleanup action.
- Risks/study notes: ACPI does not tie logs to a specific TPM, so multiple ACPI TPMs can read the same log; TPM2 path explicitly validates the first event as a SpecID event and returns `-ENODEV` so EFI can be tried next.

## `sources/bpf-next/drivers/char/tpm/eventlog/common.c`
- Central event-log orchestration: chooses ACPI, then EFI, then OF backends, and exposes logs through `securityfs`.
- Key symbols: `tpm_read_log()`, `tpm_bios_log_setup()`, `tpm_bios_log_teardown()`, and `tpm_bios_measurements_ops` wrapping seq-file open/release with TPM device refcounting.
- Dependencies: `securityfs`, seq_file API, backend readers declared in `common.h`, and seq ops implemented in `tpm1.c`/`tpm2.c`.
- Integration role: called during `tpm_chip_register()`; creates `<securityfs>/<chip>/binary_bios_measurements`, plus `ascii_bios_measurements` for TPM1 only.
- Risks/study notes: virtual TPMs skip eventlog setup entirely; backend fallback semantics depend on `-ENODEV` specifically, so other errors stop probing.

## `sources/bpf-next/drivers/char/tpm/eventlog/common.h`
- Small interface layer exposing eventlog seq-ops and firmware-log reader entry points.
- Uses `#if defined(CONFIG_ACPI/CONFIG_OF/CONFIG_EFI)` stubs returning `-ENODEV`, letting common orchestration compile regardless of backend presence.
- Important exported symbols: `tpm1_ascii_b_measurements_seqops`, `tpm1_binary_b_measurements_seqops`, `tpm2_binary_b_measurements_seqops`.
- Integration role: keeps eventlog/common.c independent of per-platform compilation details.
- Study note: the stub pattern is important to understand the backend probing chain in `tpm_read_log()`.

## `sources/bpf-next/drivers/char/tpm/eventlog/efi.c`
- Reads TPM2 firmware event logs from EFI configuration tables and optionally appends the EFI “final events” log.
- Key symbols: `tpm_read_log_efi()`, `efi.tpm_log`, `efi.tpm_final_log`, and `efi_tpm_final_log_size`.
- Dependencies: EFI global state, `memremap()/memunmap()`, `devm_kmemdup()`, `devm_krealloc()`, and TPM2-only firmware log structures.
- Integration role: second eventlog backend after ACPI; returns the log format version from EFI so callers pick TPM2 seq-ops.
- Risks/study notes: only TPM2 is supported here; final-log merge trusts EFI-provided sizes and subtracts `final_events_preboot_size`, so malformed firmware data would be a boundary-sensitive area.

## `sources/bpf-next/drivers/char/tpm/eventlog/of.c`
- Reads firmware event logs from device tree on OF platforms, including reserved-memory based logs and legacy `linux,sml-*` properties.
- Key symbols: `tpm_read_log_of()`, `tpm_read_log_memory_region()`, and handling for `"powered-while-suspended"` plus IBM `vtpm` compatibles.
- Dependencies: OF core/property APIs, reserved-memory translation, `devm_memremap()`, and `devm_kmemdup()`.
- Integration role: final fallback eventlog backend; also sets `TPM_CHIP_FLAG_ALWAYS_POWERED` from DT metadata.
- Risks/study notes: code has explicit endianness branching for physical TPM vs IBM vTPM nodes; wrong DT encoding would corrupt base/size parsing.

## `sources/bpf-next/drivers/char/tpm/eventlog/tpm1.c`
- Implements seq-file iteration and rendering for TPM1/TCPA event logs, both binary passthrough and human-readable ASCII.
- Key symbols: `tpm1_bios_measurements_start/next/show`, `get_event_name()`, `tcpa_event_type_strings`, and `tcpa_pc_event_id_strings`.
- Dependencies: `struct tcpa_event` layout and endian helpers from `linux/tpm_eventlog.h`; seq-file consumers in `eventlog/common.c`.
- Integration role: supplies `tpm1_ascii_b_measurements_seqops` and `tpm1_binary_b_measurements_seqops` used when the log format is TPM1.2.
- Risks/study notes: parser manually walks variable-length records and treats zero type+size as terminator; boundary checks are present but worth scrutiny because pointer arithmetic happens on opaque firmware data.

## `sources/bpf-next/drivers/char/tpm/eventlog/tpm2.c`
- Implements seq-file iteration for TPM2 “crypto agile” logs, including the special first SpecID event.
- Key symbols: `calc_tpm2_event_size()`, `tpm2_bios_measurements_start/next/show`, and `SEQ_START_TOKEN` handling for the header event.
- Dependencies: `__calc_tpm2_event_size()` and TPM2 event structures from `linux/tpm_eventlog.h`.
- Integration role: supplies `tpm2_binary_b_measurements_seqops` for the binary eventlog file exposed by `eventlog/common.c`.
- Risks/study notes: there is no ASCII renderer here; record walking depends on correct event sizing from untrusted firmware log contents, so size/bounds logic is the main thing to study.

## `sources/bpf-next/drivers/char/tpm/st33zp24/Kconfig`
- Defines STMicroelectronics ST33ZP24 TPM1.2 core config plus separate I2C and SPI transport options.
- `TCG_TIS_ST33ZP24` is a hidden core tristate selected by bus-specific configs; both bus drivers depend only on their transport subsystem and select the core.
- Integration role: this sub-Kconfig is included from the parent TPM Kconfig and controls objects in `st33zp24/Makefile`.
- Study note: unlike generic TIS, this family has its own core/transport stack rather than selecting `TCG_TIS_CORE`.

## `sources/bpf-next/drivers/char/tpm/st33zp24/Makefile`
- Builds the ST33ZP24 family as three modules: core `tpm_st33zp24.o`, I2C frontend `tpm_st33zp24_i2c.o`, and SPI frontend `tpm_st33zp24_spi.o`.
- `st33zp24.o` contains shared TPM protocol logic and PM callbacks; `i2c.o` and `spi.o` provide physical transport ops.
- Integration role: mirrors the ST33 Kconfig split and keeps bus-specific code out of the common TPM core objects.
- Study note: transport modules depend on exported symbols from `st33zp24.c`.

## `sources/bpf-next/drivers/char/tpm/st33zp24/i2c.c`
- Provides the ST33ZP24 I2C transport implementation and registers an `i2c_driver`.
- Key symbols: `struct st33zp24_i2c_phy`, `write8_reg()`, `read8_reg()`, `i2c_phy_ops`, `st33zp24_i2c_probe()/remove()`, plus OF/ACPI/I2C ID tables.
- Dependencies: I2C master send/recv APIs, shared ST33 core entry points `st33zp24_probe()`/`st33zp24_remove()`, and PM hooks from the core file.
- Integration role: adapts ST33 register access to the bus protocol, then delegates all TPM semantics to `st33zp24.c`.
- Risks/study notes: read path depends on writing a dummy byte and treats successful pre-read as exactly 2 bytes sent; short transfers and adapter quirks matter here.

## `sources/bpf-next/drivers/char/tpm/st33zp24/spi.c`
- Provides the ST33ZP24 SPI transport, including protocol framing, device-specific status codes, and latency probing.
- Key symbols: `st33zp24_status_to_errno()`, `st33zp24_spi_send()`, `st33zp24_spi_read8_reg()`, `st33zp24_spi_evaluate_latency()`, and `spi_phy_ops`.
- Dependencies: SPI sync transfer API, shared ST33 core probe/remove/PM routines, and ST33 register/protocol constants local to this file.
- Integration role: SPI frontend for the shared ST33 core; probe first learns chip latency by reading `TPM_INTF_CAPABILITY`.
- Risks/study notes: send and recv return conventions differ subtly; `st33zp24_spi_read8_reg()` returns raw status, while `st33zp24_spi_recv()` converts to byte count only on success.

## `sources/bpf-next/drivers/char/tpm/st33zp24/st33zp24.c`
- Main ST33ZP24 TPM1.2 implementation: locality management, FIFO send/recv, interrupt/poll wait logic, chip registration, and suspend/resume behavior.
- Key symbols: `st33zp24_send()`, `st33zp24_recv()`, `wait_for_stat()`, `get_burstcount()`, `st33zp24_probe()/remove()`, PM exports, and `st33zp24_tpm` (`struct tpm_class_ops`).
- Dependencies: generic TPM lifecycle helpers from the core (`tpmm_chip_alloc()`, `tpm_chip_register()`, `tpm_pm_suspend()/resume()`, `tpm1_do_selftest()`), GPIO/ACPI helpers, and transport ops from `st33zp24.h`.
- Integration role: shared logic behind both ST33 I2C and SPI modules; bus drivers supply `phy_id` and `send/recv` methods only.
- Risks/study notes: locality and IRQ handling are stateful and timing-sensitive; `check_locality()` interprets positive recv status as success, so transport return conventions must match exactly.

## `sources/bpf-next/drivers/char/tpm/st33zp24/st33zp24.h`
- Shared ST33ZP24 interface/header defining driver-private state and transport ops ABI.
- Important symbols: device names `TPM_ST33_I2C`/`TPM_ST33_SPI`, `TPM_WRITE_DIRECTION`, `ST33ZP24_BUFSIZE`, `struct st33zp24_dev`, `struct st33zp24_phy_ops`, and exported probe/remove/PM prototypes.
- Dependencies: `struct tpm_chip`, `struct gpio_desc`, and bus frontend implementations.
- Integration role: contract between `st33zp24.c` and bus-specific drivers.
- Study note: `struct st33zp24_dev` stores IRQ queueing and optional LPCPD GPIO, which explains the PM split in the core logic.

## `sources/bpf-next/drivers/char/tpm/tpm-buf.c`
- Utility layer for constructing and parsing TPM command/response buffers on a single page of storage.
- Key symbols: `tpm_buf_init/reset/destroy`, sized-buffer variants for TPM2B, append helpers (`u8/u16/u32/handle`), and read helpers with boundary tracking.
- Dependencies: TPM header formats from public Linux TPM headers and internal `struct tpm_buf` semantics from included headers.
- Integration role: foundational helper used throughout TPM1/TPM2 command code, session code, and sysfs/protocol helpers.
- Risks/study notes: append overflow and read boundary errors are sticky flags, often logged via `WARN`; callers need to respect the distinction between command buffers and TPM2B buffers.

## `sources/bpf-next/drivers/char/tpm/tpm-chip.c`
- Core TPM device lifecycle manager: chip allocation, start/stop, registration, char-device publication, hwrng hookup, sysfs compatibility links, and unregister/shutdown cleanup.
- Key symbols: `tpm_chip_start()/stop()`, `tpm_try_get_ops()/tpm_put_ops()`, `tpm_chip_alloc()/tpmm_chip_alloc()`, `tpm_chip_bootstrap()`, `tpm_chip_register()/unregister()`, and global classes `tpm_class`/`tpmrm_class`.
- Dependencies: IDR device-number management, work-space initialization from `tpm2_init_space()`, eventlog/sysfs/PPI helpers, and optional TPM2 HMAC session teardown.
- Integration role: every transport/vendor driver eventually allocates a `tpm_chip` and calls `tpm_chip_register()` through this file.
- Risks/study notes: shutdown/unregister paths intentionally null `chip->ops` under `ops_sem`; any caller holding stale references would break badly, so the get/put ops protocol is central.

## `sources/bpf-next/drivers/char/tpm/tpm-dev-common.c`
- Shared read/write/poll implementation for TPM character devices, including async nonblocking transmission and user-read timeout handling.
- Key symbols: `tpm_dev_transmit()`, `tpm_common_open/read/write/poll/release()`, `tpm_dev_async_work()`, `tpm_timeout_work()`, and module-global `tpm_dev_wq`.
- Dependencies: `tpm_try_get_ops()/tpm_put_ops()`, `tpm_transmit()`, TPM2 space management (`tpm2_prepare_space()/commit_space()/flush_space()`), timers, workqueues, and `struct file_priv` from `tpm-dev.h`.
- Integration role: shared by raw `/dev/tpmX` and, elsewhere in the subsystem, resource-manager style interfaces using `tpm_space`.
- Risks/study notes: nonblocking writes queue work and report command errors on the subsequent read path; the deprecated 120-second user read timeout zeroes buffered responses asynchronously.

## `sources/bpf-next/drivers/char/tpm/tpm-dev.c`
- Thin wrapper exposing the legacy raw TPM char device file operations.
- Key symbols: `tpm_open()`, `tpm_release()`, and exported `tpm_fops`.
- Dependencies: common I/O logic from `tpm-dev-common.c` and `chip->is_open` bit serialization in `struct tpm_chip`.
- Integration role: binds `inode->i_cdev` back to the owning `tpm_chip`, enforces single-opener semantics, and delegates I/O to common helpers.
- Risks/study notes: only one process may own `/dev/tpmX` at a time; resource-manager devices are intentionally separate.

## `sources/bpf-next/drivers/char/tpm/tpm-dev.h`
- Private header for TPM char-device state and helper declarations.
- Defines `struct file_priv`, which carries per-open buffered command/response state, async work items, timer, waitqueue, and optional `tpm_space`.
- Integration role: shared contract between `tpm-dev.c` and `tpm-dev-common.c`.
- Study note: `data_buffer` is fixed at `TPM_BUFSIZE`, so user writes are bounded before transmission.

## `sources/bpf-next/drivers/char/tpm/tpm-interface.c`
- Generic command transport layer sitting above bus drivers: duration calculation, synchronous/asynchronous transmit flow, retry handling, PCR APIs, PM hooks, RNG access, and subsystem init/exit.
- Key symbols: `tpm_transmit()`, `tpm_try_transmit()`, `tpm_transmit_cmd()`, `tpm_pcr_read()`, `tpm_pcr_extend()`, `tpm_get_random()`, `tpm_pm_suspend()/resume()`, and `tpm_init()/tpm_exit()`.
- Dependencies: lower-level `tpm_class_ops` methods supplied by each chip driver, TPM1/TPM2 command helpers, char-device common init, and module parameter `suspend_pcr`.
- Integration role: central execution path for both in-kernel TPM consumers and userspace-mediated command submission.
- Risks/study notes: TPM2 retry/testing semantics are handled here by restoring the saved command header/handles; incorrect buffer mutation by callers would break retries.

## `sources/bpf-next/drivers/char/tpm/tpm-sysfs.c`
- Builds TPM sysfs attribute groups, including TPM1 legacy attributes and TPM2 per-bank PCR directories.
- Key symbols: attribute show/store handlers (`pubek`, `pcrs`, `enabled`, `caps`, `cancel`, `timeouts`, `tpm_version_major`, `null_name`), macro-generated `pcr-<hash>` groups, and `tpm_sysfs_add_device()`.
- Dependencies: TPM1/TPM2 command helpers, `tpm_buf`, `struct tpm_chip` bank allocation info, and optional TPM2 HMAC state for `null_name`.
- Integration role: called before device registration so `chip->groups` is populated for the TPM class device.
- Risks/study notes: PCR sysfs files are pre-generated for 24 indices regardless of actual availability; missing PCRs fail at read time rather than being omitted.

## `sources/bpf-next/drivers/char/tpm/tpm.h`
- Main internal TPM subsystem header for this directory: constants, capability structures, internal APIs, and cross-file declarations.
- Important content: buffer/device limits (`TPM_BUFSIZE`, `TPM_NUM_DEVICES`, `TPM_MAX_RNG_DATA`), TPM1 capability structs/unions, timeout helper `tpm_msleep()`, and prototypes for TPM1/TPM2/eventlog/space/session helpers.
- Dependencies: public Linux TPM headers plus optional x86 CPU info and ACPI-specific PPI hooks.
- Integration role: shared backbone across virtually every file in this subset.
- Study note: this header shows the subsystem split clearly: transport/chip lifecycle, TPM1 commands, TPM2 commands/spaces/sessions, eventlog, and char-device plumbing.

## `sources/bpf-next/drivers/char/tpm/tpm1-cmd.c`
- Implements TPM1 internal command set: timeouts/durations discovery, startup/selftest, capability reads, PCR read/extend, RNG, save-state suspend support, and bank allocation bootstrap.
- Key symbols: `tpm1_calc_ordinal_duration()`, `tpm1_get_timeouts()`, `tpm1_getcap()`, `tpm1_get_random()`, `tpm1_pcr_read()`, `tpm1_do_selftest()`, `tpm1_pm_suspend()`, `tpm1_auto_startup()`.
- Dependencies: generic transmit/buffer helpers, TPM1 ordinal constants, and `chip->ops` vendor overrides for timeout/duration fixups.
- Integration role: TPM1 half of the generic interface layer and sysfs/eventlog startup plumbing.
- Risks/study notes: code contains several firmware-quirk workarounds, including misreported time units and retry loops around `SaveState`; these branches are important for behavior on older hardware.

## `sources/bpf-next/drivers/char/tpm/tpm2-cmd.c`
- Implements TPM2 internal commands: timeout defaults, PCR read/extend, RNG, capability/property queries, protocol probing, command-attribute table loading, startup/selftest, bank discovery, and firmware-upgrade-mode detection.
- Key symbols: `tpm2_find_hash_alg()`, `tpm2_pcr_read()`, `tpm2_pcr_extend()`, `tpm2_get_random()`, `tpm2_get_tpm_pt()`, `tpm2_probe()`, `tpm2_get_pcr_allocation()`, `tpm2_get_cc_attrs_tbl()`, `tpm2_auto_startup()`.
- Dependencies: `tpm_buf`, TPM2 command constants/public header types, and optional HMAC session helpers; module param `disable_pcr_integrity` weakens authenticated PCR extend.
- Integration role: TPM2 half of the generic interface layer and prerequisite for TPM2 spaces/sessions/resource-manager behavior.
- Risks/study notes: many helpers return positive TPM RCs and only later normalize them; callers must preserve the TPM-vs-errno distinction carefully.

## `sources/bpf-next/drivers/char/tpm/tpm2-sessions.c`
- Implements TPM2 HMAC sessions, salted session-key derivation, command/response HMAC verification, and optional parameter encryption/decryption.
- Key symbols: `struct tpm2_auth`, `tpm2_start_auth_session()`, `tpm2_end_auth_session()`, `tpm_buf_append_name()`, `tpm_buf_append_hmac_session()`, `tpm_buf_fill_hmac_session()`, `tpm_buf_check_hmac_response()`, and null-primary creation helpers.
- Dependencies: enabled only with `CONFIG_TCG_TPM2_HMAC`; relies on kernel crypto KPP/ECDH, SHA-256/HMAC, AES-CFB, randomness, and TPM2 context save/load helpers.
- Integration role: security overlay used by TPM2 command paths that want integrity/confidentiality on the TPM bus, and initialization hook from `tpm2_auto_startup()`.
- Risks/study notes: the trust model explicitly cannot protect the initial `CreatePrimary` against an active MITM; this file also manages sensitive material in memory, so cleanup/error paths matter.

## `sources/bpf-next/drivers/char/tpm/tpm2-space.c`
- Implements TPM2 resource-manager “space” virtualization: save/load contexts and sessions, map physical transient handles to virtual handles, and maintain per-file TPM state.
- Key symbols: `tpm2_init_space()`, `tpm2_del_space()`, `tpm2_prepare_space()`, `tpm2_commit_space()`, `tpm2_save_context()`, `tpm2_load_context()`, `tpm2_flush_space()`, and `tpm_devs_add()/remove()`.
- Dependencies: TPM2 context commands, command-attribute table from `tpm2_get_cc_attrs_tbl()`, `struct tpm_space` backing buffers, and the `tpmrm` device class.
- Integration role: core of `/dev/tpmrmX` semantics and used in common char-device transmit logic when a `tpm_space` is attached.
- Risks/study notes: handle remapping is table-driven and fragile to malformed commands/responses; save/load failures can flush the entire space to recover consistency.

## `sources/bpf-next/drivers/char/tpm/tpm_atmel.c`
- Legacy Atmel TPM 1.1 platform driver using SuperIO probing plus platform-device registration rather than modern bus enumeration.
- Key symbols: `atmel_verify_tpm11()`, `atmel_get_base_addr()`, `tpm_atml_send()/recv()/status()/cancel()`, `tpm_atmel` ops, and module init/exit glue.
- Dependencies: direct port I/O (`inb/outb`), I/O region reservation, platform driver/device core, and generic TPM lifecycle helpers.
- Integration role: vendor-specific hardware frontend exposing an old Atmel register interface through the common TPM stack.
- Risks/study notes: this is highly hardware-specific and uses global `pdev`; cleanup ordering and manual region ownership are more brittle than bus-managed drivers.

## `sources/bpf-next/drivers/char/tpm/tpm_crb.c`
- TPM2 CRB transport driver for ACPI-described devices, handling multiple start methods including plain CRB, ACPI-start, ARM SMC, Arm FF-A, and Microsoft Pluton doorbells.
- Key symbols: `struct crb_priv`, locality/control helpers (`__crb_request_locality`, `__crb_cmd_ready`, `__crb_go_idle`), `crb_send()/recv()/cancel()`, `crb_map_io()`, `crb_acpi_probe()`, and `tpm_crb` ops.
- Dependencies: ACPI TPM2 table parsing, memory-resource mapping, optional ARM SMCCC and FF-A hooks, generic TPM lifecycle, and PM via `tpm_pm_suspend()/resume()`.
- Integration role: primary TPM2 firmware/hardware transport on modern ACPI systems; it sets `TPM_CHIP_FLAG_TPM2`, bootstraps the chip, optionally disables hwrng on AMD x86, then registers with the common core.
- Risks/study notes: this file is quirk-heavy because firmware tables are often inconsistent; start-method-specific behavior, resource fixups, and locality/control register sequencing are the critical study areas.
