## `sources/bpf-next/drivers/ptp/ptp_ines.c`
- Purpose: platform driver for the ZHAW InES FPGA PTP timestamping core, exposing three `mii_timestamper` channels backed by one shared clock/register block.
- Important symbols/config: dense register map macros (`GLOBAL`, `PORT_CONF`, `TS_STAT_*`, FIFO status bits), fixed topology constants (`INES_N_PORTS=3`, `INES_FIFO_DEPTH=90`, `INES_MAX_EVENTS=100`), and per-port state in `struct ines_port` with RX event pool/list plus deferred TX timestamp completion.
- Dependencies: Linux PHY/MII timestamping APIs, PTP packet parsing/classification (`ptp_classify_raw`, `ptp_parse_header`, `ptp_get_msgtype`), delayed work, OF/platform resource mapping, and `register_mii_tstamp_controller()`.
- Integration role: `ines_ptp_ctrl_probe()` maps MMIO, initializes per-port work/queues, registers the shared controller, and later `probe_channel()` binds each PHY-facing port by DT node and index.
- Risks: list insertion in probe uses `list_add_tail(&ines_clocks, &clock->list)`, which is reversed relative to normal `list_add_tail(new, head)` usage and looks like a hard bug; RX/TX FIFO matching relies on exact clock identity/port/sequence correlation and silently drops expired pool entries; one-step TX only applies to Sync/PDelayResp; no explicit hardware reset sequence is used despite reset bit definitions.
- Study notes: `ines_match()` is the semantic center for correlating hardware FIFO entries to packets; RX timestamps are cached in software because packet arrival and FIFO readout are decoupled, while TX uses a single outstanding `tx_skb` and delayed polling.

## `sources/bpf-next/drivers/ptp/ptp_kvm_arm.c`
- Purpose: ARM-specific capability layer for the generic KVM virtual PTP clock.
- Important symbols/config: `kvm_arch_ptp_init()` checks `kvm_arm_hyp_service_available(ARM_SMCCC_KVM_FUNC_PTP)` and converts missing service support to `-EOPNOTSUPP`; `kvm_arch_ptp_get_clock()` delegates to `kvm_arch_ptp_get_crosststamp()`.
- Dependencies: ARM SMCCC/KVM hypervisor service discovery and an architecture-provided `kvm_arch_ptp_get_crosststamp()` implementation.
- Integration role: thin arch hook consumed by `ptp_kvm_common.c`; it only answers “is the service available?” and “fetch clock now”.
- Risks: no local fallback path exists; if the hypervisor advertises no PTP service, the whole common driver refuses to load.
- Study notes: this file is intentionally minimal; the interesting lifetime and PTP class registration logic lives in the common file.

## `sources/bpf-next/drivers/ptp/ptp_kvm_common.c`
- Purpose: common guest-side PTP clock driver for KVM, registering a read-only PHC named `"KVM virtual PTP"`.
- Important symbols/config: `struct kvm_ptp_clock`, `ptp_kvm_get_time_fn()` for `get_device_system_crosststamp()`, and `ptp_kvm_caps` with all adjustment/set operations returning `-EOPNOTSUPP`.
- Dependencies: architecture hooks from `linux/ptp_kvm.h`, PTP core registration, system/device crosststamp helpers, and KVM paravirt headers.
- Integration role: module init calls `kvm_arch_ptp_init()`, installs static capability table, registers the clock, and exposes cross-timestamping through `getcrosststamp`.
- Risks: global spinlock serializes all accesses; the clock is strictly read-only; error handling assumes arch hooks return stable cycle/time pairs while preemption is disabled.
- Study notes: `ptp_kvm_gettime()` and `ptp_kvm_getcrosststamp()` are separate because plain time reads only need `kvm_arch_ptp_get_clock()`, while correlated reads route through the crosststamp framework.

## `sources/bpf-next/drivers/ptp/ptp_kvm_x86.c`
- Purpose: x86 implementation of the KVM virtual PTP backend using the `KVM_HC_CLOCK_PAIRING` hypercall and pvclock/TSC conversion.
- Important symbols/config: `clock_pair_gpa`, `clock_pair`/`clock_pair_glbl`, encrypted-guest handling via `set_memory_decrypted()/set_memory_encrypted()`, and `kvm_arch_ptp_get_crosststamp()` which pairs host wallclock with guest pvclock cycles.
- Dependencies: KVM paravirt detection, pvclock/TSC helpers, confidential-computing memory encryption APIs, and the hypercall ABI constants.
- Integration role: provides init/exit/gettime/crosststamp functions consumed by `ptp_kvm_common.c`.
- Risks: correctness depends on pvclock version stability around the hypercall; encrypted guests need explicit decrypted shared memory; failure to obtain pvti CPU0 or unsupported hypercall disables the feature cleanly.
- Study notes: `kvm_arch_ptp_get_crosststamp()` loops on `pvclock_read_retry()` because the returned host TSC is only meaningful if pvclock conversion parameters stay unchanged.

## `sources/bpf-next/drivers/ptp/ptp_mock.c`
- Purpose: mock PTP hardware clock implementation for virtual devices, built on `timecounter/cyclecounter` over `ktime_get_raw_ns()`.
- Important symbols/config: fixed-point tuning constants (`MOCK_PHC_CC_SHIFT`, `MOCK_PHC_CC_MULT`, `MOCK_PHC_FADJ_*`), `struct mock_phc`, and worker refresh interval (`HZ * 5`) to prevent `timecounter` overflow constraints from being exceeded.
- Dependencies: PTP core, `linux/ptp_mock.h`, timecounter/cyclecounter APIs, and module-exported helper entry points.
- Integration role: exported `mock_phc_create()`, `mock_phc_destroy()`, and `mock_phc_index()` let other virtual drivers embed a controllable PHC without real hardware.
- Risks: `adjfine`/`settime`/`adjtime` are purely software effects relative to `CLOCK_MONOTONIC_RAW`; refresh worker is required to keep large cycle deltas safe; no crosststamp support is provided.
- Study notes: unlike the virtual clock wrapper in `ptp_vclock.c`, this is a standalone PHC object intended for other drivers to instantiate directly.

## `sources/bpf-next/drivers/ptp/ptp_netc.c`
- Purpose: PCI PTP timer driver for NXP NETC V4 hardware, supporting base clock operations plus PPS, periodic outputs, external timestamping, and per-output loopback.
- Important symbols/config: large NETC register map, `struct netc_timer`, periodic pulse state `struct netc_pp`, fixed-point `period` representation (high 32 bits integral ns, low 32 bits fractional), and hardware limits such as `NETC_TMR_FIPER_NUM=3`, `NETC_TMR_ALARM_NUM=2`.
- Dependencies: PCI/MSI-X, NETC global MMIO helpers, DT clock discovery from the PCI device node, PTP core event APIs, and generic helpers like `adjust_by_scaled_ppm()`.
- Integration role: `netc_timer_probe()` sets up PCI BAR access, revision-specific alarm count, clock-source selection, IRQs, timer initialization, and PHC registration; ISR converts timer alarms/PPS/ETTS events into `ptp_clock_event()` calls.
- Risks: many operations temporarily disable/re-enable FIPER state to preserve coherence during time/period changes; period validation is tightly tied to current `clk_freq` and prescaler; only one PPS channel can be reserved at a time; rev `4.1` reduces available alarms and constrains feature concurrency.
- Study notes: the driver separates three timing domains cleanly: base time (`CNT`/`OFF`), periodic pulse generation (`ALARM` + `FIPER`), and capture (`ETTS`); `netc_timer_adjust_period()` is the key path for frequency correction because it updates both integral and fractional timer period components.

## `sources/bpf-next/drivers/ptp/ptp_ocp.c`
- Purpose: very large multi-board Open Compute TimeCard driver covering Facebook/Celestica, Orolia ART, and ADVA variants, with PHC, EEPROM/NVMEM, SPI flash update, serial ports, I2C, timestamp inputs, signal generators, SMA routing, sysfs/debugfs, and DPLL integration.
- Important symbols/config: board MMIO register structs (`ocp_reg`, `tod_reg`, `ts_reg`, `signal_reg`, etc.), resource tables (`ocp_fb_resource`, `ocp_art_resource`, `ocp_adva_resource`, `ocp_adva_x1_resource`), feature caps (`OCP_CAP_BASIC/SIGNAL/FREQ`), SMA selector tables, and `struct ptp_ocp` as the central state object.
- Dependencies: PCI, devlink firmware flashing, platform child registration for I2C/SPI/UART, NVMEM/MTD, PTP core, PPS, DPLL framework, sysfs/debugfs, delayed work, and many board-specific FPGA register blocks.
- Integration role: probe allocates a devlink-backed `ptp_ocp`, creates a custom `timecard` device, allocates IRQ vectors, registers resources from the selected board table, registers the PHC, exposes sideband interfaces, then attaches DPLL pins for SMA routing/state reporting.
- Risks: complexity is high and feature availability is board/firmware-version dependent; resource-table ordering matters because board init runs as a synthetic final resource; `ptp_ocp_init_clock()` writes `servo_drift_p` into both `servo_drift_p` and `servo_drift_i`, which looks like a visible copy/paste bug; multiple user-facing control planes exist simultaneously (`ptp_clock_info`, sysfs, debugfs, devlink, DPLL), increasing state-consistency burden.
- Study notes: the best reading path is resource registration -> board init -> PHC ops -> external source handlers (`ptp_ocp_ts_enable`, `ptp_ocp_signal_enable`) -> sysfs/debugfs controls; the resource tables encode much of the board ABI, including IRQ vector meaning and child device wiring.

## `sources/bpf-next/drivers/ptp/ptp_pch.c`
- Purpose: PTP PHC driver for Intel EG20T/LAPIS PCH hardware with direct exported helpers for timestamp channel consumers.
- Important symbols/config: `struct pch_ts_regs`, `DEFAULT_ADDEND`, `TICKS_NS_SHIFT`, `PCH_TSE_*` interrupt bits, and exported accessors such as `pch_tx_snap_read()`, `pch_rx_snap_read()`, `pch_ch_control_write()`, and station-address programming.
- Dependencies: PCI managed enable/iomap, PTP core, shared IRQ handling, non-atomic 64-bit MMIO helpers, and MAC address parsing.
- Integration role: probe enables the device, maps BAR1, registers a PHC, requests IRQ, resets the block, seeds addend/target/event state, and enables Ethernet timestamping selection.
- Risks: external timestamp enablement is software-only booleans with no per-channel hardware mask handling in `ptp_pch_enable()`; ISR reads `asms_hi` for both EXTS channels, so channel semantics depend on hardware layout; station address is a module parameter parsed at load time.
- Study notes: this driver doubles as a small hardware service library because several low-level channel/timestamp accessors are exported for other kernel code.

## `sources/bpf-next/drivers/ptp/ptp_private.h`
- Purpose: private core header for the PTP subsystem, defining internal queue, clock, and virtual-clock structures plus shared helper declarations.
- Important symbols/config: queue sizing constants (`PTP_MAX_TIMESTAMPS`, `PTP_DEFAULT_MAX_VCLOCKS`, `PTP_MAX_CHANNELS`), `struct timestamp_event_queue`, internal `struct ptp_clock`, and `struct ptp_vclock`.
- Dependencies: PTP char device/sysfs/core internals, POSIX clock framework, debugfs, kthread worker support, and PPS.
- Integration role: shared contract between core source files such as `ptp_sysfs.c`, `ptp_vclock.c`, and the rest of the subsystem.
- Risks: `ptp_vclock_in_use()` returns `true` on interrupted mutex acquisition, effectively treating signal interruption as “in use”; several fields are concurrency-sensitive (`tsevqs`, `n_vclocks`, pin config), so call-site locking discipline matters.
- Study notes: `queue_cnt()` is explicitly documented as lockless-reader-safe because writers only advance `tail`; `ptp_clock_freerun()` encodes a core policy decision: without cycle support, the presence of virtual clocks forces freerun behavior.

## `sources/bpf-next/drivers/ptp/ptp_qoriq.c`
- Purpose: Freescale/NXP QorIQ/eTSEC/FM/DPAA2/ENETC PTP timer driver, including generic initialization helpers exported for reuse.
- Important symbols/config: counter/alarm/fiper access helpers, `extts_clean_up()`, shared ISR `ptp_qoriq_isr()`, auto-configuration path based on reference clock (`ptp_qoriq_auto_config()`), and support flags for eTSEC layout, ETTS FIFO, and third FIPER channel.
- Dependencies: platform device/OF, clock framework, PTP core, SoC-specific register definitions from `linux/fsl/ptp_qoriq.h`, IRQ handling, and endianness-specific MMIO ops.
- Integration role: `ptp_qoriq_init()` is both the local probe backend and an exported helper for other QorIQ-family drivers; it sets timing parameters, register layout, initial time, FIPER/alarm programming, and PHC registration.
- Risks: time adjustment path differs for LS1021A/eTSEC (`tmr_cnt` write) versus others (`tmroff` write); automatic configuration assumes reference clock >100 MHz and chooses a nominal frequency factor of 1 GHz; probe uses manual `request_resource`/`ioremap`/`free_irq`, so teardown ordering matters.
- Study notes: the timing model is “raw counter + offset”; `set_alarm()` and `set_fipers()` are re-run after time changes to keep PPS alignment intact.

## `sources/bpf-next/drivers/ptp/ptp_s390.c`
- Purpose: registers two read-only PTP clocks on s390: one backed by STCKE and one by QPT/PTFF.
- Important symbols/config: `ptp_s390_stcke_info`, `ptp_s390_qpt_info`, conversion helpers from TOD/EITOD to `timespec64`, and crosststamp support only for the STCKE-backed clock.
- Dependencies: s390 STP/TOD architecture instructions (`store_tod_clock_ext`, `ptff`), PTP core, and `ptp_private.h`.
- Integration role: module init registers both clocks globally without any device instance; exit unregisters both.
- Risks: all adjustment and set operations return `-EOPNOTSUPP`; STCKE reads depend on `stp_enabled()`, while QPT assumes `ptff()` availability through architecture support.
- Study notes: this is a pure architecture adapter, not a bus driver; it demonstrates PHC registration without a backing `struct device`.

## `sources/bpf-next/drivers/ptp/ptp_sysfs.c`
- Purpose: generic sysfs surface for PHCs, including basic capability reporting, EXTS/PPS/PEROUT controls, FIFO dequeue, virtual-clock management, and dynamic pin attribute groups.
- Important symbols/config: top-level `ptp_group`, store handlers for `extts_enable`, `period`, `pps_enable`, `n_vclocks`, `max_vclocks`, and pin helpers `ptp_populate_pin_groups()` / `ptp_cleanup_pin_groups()`.
- Dependencies: PTP core internals from `ptp_private.h`, capability checks, device iteration, and virtual clock helpers from `ptp_vclock.c`.
- Integration role: exported `ptp_groups[]` becomes the common sysfs ABI for registered clocks; physical clocks can additionally get generated `/pins/*` attributes from their pin descriptors.
- Risks: sysfs `fifo` drains only the first queue in `ptp->tsevqs`; vclock creation/deletion mutates both child devices and the cached `vclock_index` array under a mutex; pin sysfs names are derived directly from `pin_config[i].name`, so uniqueness and lifetime of those names matter.
- Study notes: `ptp_is_attribute_visible()` is the feature gate that hides unsupported files based on `ptp_clock_info`; virtual-clock controls are intentionally hidden for already-virtual clocks.

## `sources/bpf-next/drivers/ptp/ptp_vclock.c`
- Purpose: software virtual-clock layer stacked on a physical PHC, with independent adjtime/adjfine state implemented via `timecounter/cyclecounter`.
- Important symbols/config: fixed-point constants mirroring the mock clock, global RCU hash `vclock_hash`, `struct ptp_vclock`, and builtin-only exported helpers `ptp_get_vclocks_index()` / `ptp_convert_timestamp()`.
- Dependencies: PTP core internals, timecounter/cyclecounter, RCU hash traversal, and physical clock callbacks such as `getcycles64`, `getcyclesx64`, and `getcrosscycles`.
- Integration role: `ptp_vclock_register()` creates a child PHC device under a physical clock, optionally enabling `gettimex64` and `getcrosststamp` if the parent exposes cycle-based methods.
- Risks: correctness depends on parent cycle reads being monotonic and comparable with `timespec64_to_ns()` conversions; `ptp_convert_timestamp()` may return zero if lookup or mutex acquisition fails; virtual clocks are refreshed periodically to bound timecounter delta growth.
- Study notes: this is not a virtualization transport; it is a local software overlay that lets one physical clock serve multiple independently disciplined virtual PHCs.

## `sources/bpf-next/drivers/ptp/ptp_vmclock.c`
- Purpose: PTP and miscdevice frontend for Amazon/LM-safe VMCLOCK shared-memory devices, usable through ACPI or DT and optionally capable of crosstimestamping against the guest system clock.
- Important symbols/config: `struct vmclock_state`, ABI validation macros (`VMCLOCK_MIN_SIZE`, `VMCLOCK_FIELD_PRESENT`), `vmclock_get_crosststamp()` shared-memory sequence protocol, optional x86/KVM-clock conversion path, and a miscdevice that exposes the ABI page via `read`/`mmap`/`poll`.
- Dependencies: platform/ACPI resource discovery, shared-memory mapping, waitqueues/notifications, `uapi/linux/vmclock-abi.h`, PTP core, and on x86 optional pvclock/KVM clock helpers.
- Integration role: probe maps the shared ABI page, validates it, allocates an instance ID/name, optionally installs ACPI or IRQ-based notifications, optionally registers a miscdevice if the page is large enough, and registers a PHC only if timing fields are present and the counter/time type can be translated.
- Risks: end-of-probe availability check uses `if (!st->miscdev.minor && !st->ptp_clock)`, but `miscdev.minor` is initialized to `MISC_DYNAMIC_MINOR`, so this does not reliably mean “miscdevice absent”; ACPI resource screening compares region size against `sizeof(st->clk)` in one path, which is only pointer-sized; shared-memory reads rely on hypervisor write barriers and bounded retry timing.
- Study notes: the core algorithm computes current time as `reference_time + (cycle_delta * period)` in fixed-point seconds, then converts UTC to TAI when an offset is present; the miscdevice exists for raw ABI access, while the PTP registration is conditional on enough semantic information being available.
