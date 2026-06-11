## `sources/bpf-next/drivers/i2c/busses/i2c-cpm.c`
- Purpose: Freescale CPM1/CPM2 I2C bus adapter using CPM parameter RAM, buffer descriptors, and CPM command engine rather than bytewise register I/O.
- Important symbols/configuration: `struct cpm_i2c` owns CPM RAM/register mappings, BD rings, DMA buffers, waitqueue, and adapter state; `CPM_MAXBD=4` and `CPM_MAX_READ=513` hard-cap message count and transfer size via `cpm_i2c_quirks`; DT properties include `fsl,cpm-command`, `clock-frequency`, `linux,i2c-class`, and optional `linux,i2c-index`.
- Dependencies: relies on CPM helpers from `asm/cpm.h` and SoC plumbing (`cpm_muram_alloc`, `cpm_command`, `get_brgfreq`, `cpm_muram_addr`), DMA coherent buffers, OF resource mapping, and Linux I2C core.
- Integration role: `cpm_i2c_xfer()` prepares CPM TX/RX buffer descriptors, starts the CPM engine, waits on interrupt-driven completion, then translates BD status to Linux errno values; probe/setup wires hardware resources and registers a numbered adapter.
- Risks: only four messages per transaction; read path depends on aligned RX DMA buffers and BD state transitions; timeout/error recovery is coarse (`cpm_i2c_force_close()` plus optional errata-specific disable); repeated-start semantics depend on BD flags and `I2C_M_NOSTART`, so this file is tightly coupled to CPM BD behavior.

## `sources/bpf-next/drivers/i2c/busses/i2c-cros-ec-tunnel.c`
- Purpose: exposes a Linux I2C adapter that tunnels transfers through the ChromeOS Embedded Controller’s `EC_CMD_I2C_PASSTHRU` command.
- Important symbols/configuration: `ec_i2c_construct_message()` serializes `struct i2c_msg[]` into EC passthrough wire format; `ec_i2c_parse_response()` maps EC status bits to `-ETIMEDOUT`, `-ENXIO`, or `-EIO`; DT/firmware property `google,remote-bus` selects the remote EC bus; adapter retries are fixed to `I2C_MAX_RETRIES`.
- Dependencies: depends on ChromeOS EC protocol headers and `cros_ec_cmd_xfer_status()`, plus standard platform-device/ACPI/OF registration.
- Integration role: this is a translation shim only; it does not touch hardware directly and registers a normal `i2c_adapter` backed by EC RPC.
- Risks: 10-bit addressing is rejected; the EC may report fewer messages than requested, so callers must accept partial transaction completion semantics; the `request_buf`/`response_buf` members in `struct ec_i2c_device` are not used by the actual transfer path, suggesting stale structure fields or an incomplete small-buffer optimization.

## `sources/bpf-next/drivers/i2c/busses/i2c-davinci.c`
- Purpose: TI DaVinci/Keystone I2C master driver with interrupt-driven transfers, runtime PM, optional GPIO-based bus recovery, and cpufreq-aware clock reprogramming.
- Important symbols/configuration: `struct davinci_i2c_dev` holds MMIO base, completion, PM/clock state, buffer pointers, and optional `has_pfunc`; `i2c_davinci_calc_clk_dividers()` derives PSC/CLKH/CLKL from input clock and target `clock-frequency`; `ti,has-pfunc` enables register-level GPIO bus recovery.
- Dependencies: uses clk, PM runtime, cpufreq notifiers, I2C recovery core, and platform firmware properties.
- Integration role: `i2c_davinci_xfer()` resumes the device, waits for bus idle, sends each message through `i2c_davinci_xfer_msg()`, and completes via `i2c_davinci_isr()`.
- Risks: transfer correctness depends on ISR/completion interaction and `buf_len` reaching zero; zero-length messages force repeat mode; recovery assumes controller GPIO mode exists when `has_pfunc` is set; suspend/resume is minimal and mostly reset-bit based.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-amdisp.c`
- Purpose: AMD ISP-specific platform wrapper around the common Synopsys DesignWare I2C core.
- Important symbols/configuration: fixed driver name `amd_isp_i2c_designware`; `amd_isp_dw_i2c_get_clk_rate()` supplies a fixed 100 MHz input clock in kHz units; probe forces `ACCESS_POLLING` because the ISP wiring has no IRQ.
- Dependencies: layered on `i2c-designware-core.h` helpers (`i2c_dw_fw_parse_and_configure`, `i2c_dw_configure`, `i2c_dw_probe`, PM helpers), plus genpd/runtime PM.
- Integration role: provides the minimal resource mapping and PM glue needed to instantiate a DW adapter on AMD ISP hardware.
- Risks: all transfers rely on polling, so latency and timeout behavior come from the DW polling path; power sequencing mixes explicit `dev_pm_genpd_resume/suspend()` with runtime PM state manipulation, which is easy to regress if core PM assumptions change.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-amdpsp.c`
- Purpose: adds AMD PSP-based arbitration/locking for DW I2C buses shared with platform firmware.
- Important symbols/configuration: global state tracks one managed bus (`psp_i2c_dev`, `psp_i2c_access_count`, reservation timer, mailbox failure latch); `psp_send_i2c_req()` retries acquire/release requests; `i2c_dw_amdpsp_probe_lock_support()` installs adapter lock ops plus internal `acquire_lock`/`release_lock`.
- Dependencies: depends on PSP mailbox/doorbell APIs, PCI root-device probing for platform generation selection, workqueues, and DW core lock hooks.
- Integration role: this is not a standalone adapter driver; it augments a DW instance so both adapter-level bus locking and controller-internal accesses honor PSP arbitration.
- Risks: implementation is intentionally global and accepts only one bound instance; on mailbox failure it permanently falls back to “assume host owns the bus”, prioritizing availability over strict arbitration; deferred release timing (`PSP_I2C_RESERVATION_TIME_MS`) means ownership can intentionally outlive a single transfer.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-baytrail.c`
- Purpose: probes BayTrail/PUNIT semaphore support and attaches hardware lock callbacks to a DW adapter.
- Important symbols/configuration: ACPI `_SEM` must evaluate nonzero; `iosf_mbi_available()` gates availability; successful probe sets `acquire_lock`, `release_lock`, and `shared_with_punit`.
- Dependencies: ACPI companion object access and IOSF MBI APIs.
- Integration role: small optional lock-support plug-in invoked by the DW platform driver.
- Risks: returns `-EPROBE_DEFER` until IOSF MBI is available; only protects buses explicitly described as shared in ACPI.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-common.c`
- Purpose: shared DW core infrastructure for register-map setup, firmware timing parsing, clock/PM helpers, controller init/disable, IRQ registration, and adapter registration.
- Important symbols/configuration: `i2c_dw_init_regmap()` auto-detects native/swabbed/16-bit register access modes from `DW_IC_COMP_TYPE`; `i2c_dw_fw_parse_and_configure()` parses timings, bus capacitance, and ACPI/OF-specific overrides; supported bus rates are restricted to 100 kHz, 400 kHz, 1 MHz, and 3.4 MHz.
- Dependencies: regmap, OF/ACPI firmware interfaces, runtime PM, clock framework, recovery core, and master/slave backends via `i2c-designware-core.h`.
- Integration role: centralizes almost all non-transport-specific DW setup so PCI/platform wrappers stay thin.
- Risks: register access mode auto-detection is critical and any mismatch breaks all later MMIO; `__i2c_dw_disable()` contains abort/retry logic for “master on hold” edge cases, so power-management or error-path changes must preserve that sequence; `shared_with_punit` alters runtime PM behavior and can mask assumptions in generic callers.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-core.h`
- Purpose: internal contract for the DW driver family: register offsets, bit definitions, model/access flags, shared state struct, and exported helper prototypes.
- Important symbols/configuration: `struct dw_i2c_dev` is the cross-file ABI, carrying hardware resources, timing fields, FIFO depths, runtime state, lock hooks, PM/recovery data, and functionality bits; `ACCESS_*` and `MODEL_*` flags drive transport quirks such as polling mode, interrupt masking, arbitration semaphores, and AMD/Wangxun models.
- Dependencies: Linux I2C core, regmap, PM, and optional slave support.
- Integration role: every DW source file in this group consumes or populates this struct and these constants.
- Risks/study notes: changes here are high blast-radius because inline helpers like `__i2c_dw_write_intr_mask()` encode polling-vs-IRQ behavior; `DW_IC_DEFAULT_FUNCTIONALITY` and `struct dw_i2c_dev` fields are the quickest entry points for understanding which features a frontend enables.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-master.c`
- Purpose: master-mode DW transfer engine, including timing computation, FIFO pumping, interrupt/polling completion, GPIO recovery setup, and AMD NAVI special handling.
- Important symbols/configuration: `i2c_dw_set_timings_master()` computes SS/FS/FP/HS counters; `i2c_dw_xfer_msg()` and `i2c_dw_read()` implement FIFO-based streaming; `i2c_dw_xfer_common()` splits transactions on `I2C_M_STOP`; `amd_i2c_dw_xfer_quirk()` is a separate polling path for `MODEL_AMD_NAVI_GPU`.
- Dependencies: uses common core helpers for locking, bus-idle wait, PM, controller init, and regmap access; optional GPIO descriptors/pinctrl/reset for recovery.
- Integration role: provides the actual `.xfer` implementation used by both PCI and platform DW adapters.
- Risks: message grouping is constrained by same-target-address and restart capabilities; timeout/error handling resets the controller aggressively; the AMD NAVI path is largely separate and only implements a subset of features, which is why protocol mangling is disabled for that model.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-pcidrv.c`
- Purpose: PCI frontend for DW I2C, including legacy per-platform timing presets and special AMD dGPU handling.
- Important symbols/configuration: `dw_pci_controller` table selects bus number policy, static HCNT/LCNT/SDA hold presets, and optional clock callbacks; `navi_amd_setup()` forces `MODEL_AMD_NAVI_GPU | ACCESS_POLLING`; PCI IDs cover Intel Medfield/Merrifield/Baytrail/Haswell/Cherrytrail/Elkhart Lake and AMD NAVI devices.
- Dependencies: PCI managed resource APIs, DW core/master setup, and `i2c-ccgx-ucsi.h` for AMD dGPU UCSI child creation.
- Integration role: allocates a `dw_i2c_dev`, configures it from PCI identity, then hands off to `i2c_dw_probe()`.
- Risks: several platforms depend on hardcoded timing presets instead of firmware data; AMD NAVI probe adds a child UCSI client after adapter registration, so failure there must unwind the adapter cleanly; bus numbering is partly derived from PCI device/function layout and is platform-specific.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-platdrv.c`
- Purpose: generic platform-device frontend for DW I2C with OF/ACPI matching, optional semaphore probing, reset/clock setup, and runtime PM enablement.
- Important symbols/configuration: match-data flags drive `ACCESS_NO_IRQ_SUSPEND`, `ACCESS_INTR_MASK`, and `ARBITRATION_SEMAPHORE`; `dw_i2c_plat_request_regs()` supports either direct MMIO or parent regmap-backed access for specific models; `i2c_dw_probe_lock_support()` walks the semaphore callback table.
- Dependencies: platform resources, reset/clock frameworks, firmware properties, DMI quirk for HWMON class, and both BayTrail/AMD PSP lock-support plugins.
- Integration role: main non-PCI instantiation path for DW controllers in DT/ACPI systems.
- Risks: probe order matters because register access, firmware timing parsing, lock support, and clock preparation are interdependent; there is an explicit assumption that runtime PM is disabled before enabling it; a property override (`wx,i2c-snps-model`) can replace match-data-derived flags.

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-slave.c`
- Purpose: DW slave-mode registration and interrupt handling.
- Important symbols/configuration: `i2c_dw_reg_slave()` switches a controller into slave mode after taking the shared hardware lock; `i2c_dw_isr_slave()` maps DW interrupts to `i2c_slave_event()` callbacks; `i2c_dw_configure_slave()` enables slave functionality unless the controller is in polling mode.
- Dependencies: shared DW state/PM/IRQ infrastructure and Linux I2C slave framework.
- Integration role: optional companion to the master driver, enabled only when `CONFIG_I2C_SLAVE` is set.
- Risks: not available in polling mode; unregistration relies on `synchronize_irq()` after masking interrupts and clearing `dev->slave`; runtime PM in `i2c_dw_reg_slave()` is not paired in the same function, so correctness depends on the unregister path.

## `sources/bpf-next/drivers/i2c/busses/i2c-digicolor.c`
- Purpose: interrupt-driven finite-state-machine driver for the Conexant Digicolor I2C controller.
- Important symbols/configuration: small command-based register set (`II_COMMAND`, `II_DATA`, `II_INTENABLE`); explicit states (`STATE_START`, `STATE_ADDR`, `STATE_WRITE`, `STATE_READ`, `STATE_STOP`); `clock-frequency` DT property selects bus rate, defaulting to standard mode.
- Dependencies: platform MMIO, one IRQ, a single clock, and Linux I2C core.
- Integration role: `dc_i2c_xfer_msg()` seeds state, enables IRQs, and waits for completion while `dc_i2c_irq()` advances the byte-level transaction.
- Risks: no bus recovery path is visible; timeout is per message and fixed to 100 ms; correct behavior depends on lock-protected state transitions in the IRQ handler, so spurious or missed interrupts will directly surface as stalls or `-EIO`.

## `sources/bpf-next/drivers/i2c/busses/i2c-diolan-u2c.c`
- Purpose: USB transport driver for the Diolan U2C-12 USB-to-I2C adapter, implemented as command batching over bulk endpoints.
- Important symbols/configuration: USB command IDs mirror device firmware; global module parameter `frequency` selects requested bus rate; `diolan_usb_transfer()` sends the queued output buffer and then drains one response per queued command.
- Dependencies: USB bulk messaging, Linux I2C core, and the adapter’s firmware command protocol.
- Integration role: converts each Linux I2C transfer into explicit START/address/data/ACK/STOP USB commands and registers a software I2C adapter.
- Risks: response/error decoding is tightly coupled to command ordering, including the heuristic that a NACK on queued command index 1 means address-phase `-ENXIO`; `frequency` is global, not per-device; block reads mutate `msg->len` after receiving the SMBus count byte; buffering is single-threaded through one adapter instance.

## `sources/bpf-next/drivers/i2c/busses/i2c-dln2.c`
- Purpose: I2C adapter driver for the DLN-2 USB/MFD device, using DLN2 transport commands through the parent MFD core.
- Important symbols/configuration: fixed command set (`DLN2_I2C_READ`, `DLN2_I2C_WRITE`, `DLN2_I2C_ENABLE`); transfer size is capped at `DLN2_I2C_MAX_XFER_SIZE` and exported via adapter quirks; one shared scratch buffer is used because only one bus transfer is expected at a time.
- Dependencies: `linux/mfd/dln2.h`, platform data providing `port`, ACPI companion propagation, and generic I2C core.
- Integration role: a child platform driver under the DLN2 MFD that exposes one Linux I2C adapter per DLN2 port.
- Risks: `dln2_i2c_xfer()` executes messages one by one as independent read/write commands, so there is no visible repeated-start/combined-transaction preservation across message boundaries; functionality bits advertise generic I2C/SMBus support, but protocol semantics are limited by the firmware command set.

## `sources/bpf-next/drivers/i2c/busses/i2c-eg20t.c`
- Purpose: PCI driver for Intel EG20T / LAPIS ML7213/ML7223/ML7831 I2C controllers, supporting one or two channels with interrupt-driven normal-mode transfers.
- Important symbols/configuration: `struct adapter_info` owns up to `PCH_I2C_MAX_DEV` channel instances; module parameters `pch_i2c_speed` and `pch_clk` globally tune timing; the code defines many buffer/EEPROM mode registers but the active transfer path uses normal mode only.
- Dependencies: PCI MMIO, shared IRQ, Linux I2C core, waitqueues, and a global mutex for bus serialization.
- Integration role: probe maps BAR1, instantiates per-channel adapters at `base + 0x100 * channel`, requests one shared IRQ, and each transfer path drives controller registers directly.
- Risks: synchronization is heavily global (`pch_event`, `pch_mutex`, module params), which increases coupling across channels; error recovery reinitializes hardware on arbitration/timeouts; several code paths mention unsupported modes, so the file contains legacy surface area beyond the active implementation.

## `sources/bpf-next/drivers/i2c/busses/i2c-elektor.c`
- Purpose: ISA/mmapped front-end for PCF8584-style adapters, delegating protocol sequencing to `i2c-algo-pcf`.
- Important symbols/configuration: module parameters `base`, `irq`, `clock`, `own`, `mmapped`; `pcf_isa_setbyte/getbyte/waitforpin()` implement the low-level hooks expected by `struct i2c_algo_pcf_data`.
- Dependencies: ISA resource management, optional PCI-based Alpha autodetection, `i2c-algo-pcf`, and raw I/O/MMIO accessors.
- Integration role: legacy adapter shim that registers one global `i2c_adapter` backed by the generic PCF algorithm.
- Risks: explicitly single-device/global design; interrupt wait logic uses one global waitqueue/pending flag; Alpha-specific probing mutates default configuration at runtime; this is legacy bus glue, so portability and concurrency expectations are low.

## `sources/bpf-next/drivers/i2c/busses/i2c-emev2.c`
- Purpose: Renesas EMEV2 I2C controller driver with both master transfers and optional slave mode callbacks.
- Important symbols/configuration: `em_i2c_reset()` programs controller mode and reenables the block; `__em_i2c_xfer()` performs start/address/data/stop sequencing around `em_i2c_wait_for_event()`; slave support is implemented in `em_i2c_slave_irq()` and registered through `.reg_slave/.unreg_slave`.
- Dependencies: platform MMIO/IRQ/clock resources and Linux I2C master/slave frameworks.
- Integration role: interrupt completion is shared between master and slave paths; the driver registers a single platform adapter with retries and timeout configured in probe.
- Risks: a busy bus immediately returns `-EAGAIN`; timeout/arbitration failures reset the whole controller; slave and master share the same IRQ/status registers, so study the interrupt path carefully when changing either mode.

## `sources/bpf-next/drivers/i2c/busses/i2c-exynos5.c`
- Purpose: Samsung Exynos HS-I2C driver supporting several hardware variants with FIFO-based auto mode, IRQ-driven transfers, bus recovery, and an atomic polling fallback.
- Important symbols/configuration: `struct exynos_hsi2c_variant` distinguishes Exynos5/7/AutoV9/8895 FIFO depth and status semantics; `exynos5_i2c_set_timing()` derives timing registers from clocks and variant rules; `clock-frequency` selects `op_clock`; `xfer_atomic` disables IRQs and polls the same state machine.
- Dependencies: platform clocks/MMIO/IRQ, OF match data, completions, and Linux I2C core.
- Integration role: `exynos5_i2c_message_start()` configures FIFO thresholds, address, transfer direction, and auto-run; `exynos5_i2c_irq()` drains/fills FIFOs and completes transfers; suspend/resume reprograms clocks and controller state in noirq phase.
- Risks: timing math is variant-specific and nontrivial, especially for high-speed and Exynos8895/AutoV9 formulas; transfer completion combines FIFO progress with a software `trans_done` latch because hardware status can be transient/read-cleared; newer variants attempt stuck-bus recovery, so regressions around manual-vs-auto mode transitions are easy to introduce.
