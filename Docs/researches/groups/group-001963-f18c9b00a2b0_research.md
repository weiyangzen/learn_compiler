## `sources/bpf-next/drivers/iio/temperature/mlx90614.c`
- **Purpose:** IIO I2C driver for Melexis MLX90614/MLX90615 IR thermopile sensors, exposing ambient/object temperature plus emissivity and low-pass filter configuration.
- **Key symbols:** `struct mlx_chip_info` abstracts per-chip register map/timings/filter tables; `mlx90614_write_word()` does EEPROM erase+write with SMBus PEC workaround; `mlx90614_read_raw()/write_raw()` implement IIO attributes; `mlx90614_sleep()/wakeup()` integrate GPIO-assisted low-power mode.
- **Dependencies:** I2C SMBus word/byte ops, optional `wakeup` GPIO, runtime PM, IIO core/sysfs, bitfield helpers.
- **Integration role:** Probe chooses chip variant via `i2c/of` match data, optionally enables autosuspend if wake GPIO exists, and registers 2 or 3 temperature channels depending on detected sensor topology.
- **Risks / study notes:** The `dual_channel` flag is subtle and worth rereading: read/probe paths appear to treat `true` as restricting channel 1 access, so the naming/logic is easy to misread. EEPROM writes are mutex-protected but ordinary temperature reads are not. Filter frequency decoding trusts EEPROM bitfields and can misindex if device contents are unexpected.

## `sources/bpf-next/drivers/iio/temperature/mlx90632.c`
- **Purpose:** Regmap-based IIO driver for MLX90632, converting raw DSP/EEPROM calibration data into processed ambient and object temperatures.
- **Key symbols:** `mlx90632_regmap` defines readable/volatile/writeable windows; `mlx90632_pwr_*()` manage sensor modes; `mlx90632_perform_measurement*()` trigger/poll conversions; the `mlx90632_calc_*()` family implements the fixed-point compensation algorithm from calibration constants.
- **Dependencies:** I2C + regmap, regulator `vdd`, runtime PM, IIO, `math64`, `iopoll`, EEPROM-backed calibration registers.
- **Integration role:** Probe powers the device, validates `EE_VERSION`, selects medical vs extended measurement type, seeds default emissivity/ambient assumptions, and uses runtime PM to switch between continuous and sleep-step modes based on interaction timing.
- **Risks / study notes:** Math is dense and stateful: object-temperature reads may switch into extended mode when raw IR exceeds `MLX90632_EXTENDED_LIMIT`. `pm_runtime_get_sync()` return value is ignored in `read_raw()`. The `regmap_read_poll_timeout()` condition in `mlx90632_perform_measurement()` looks counterintuitive relative to the “DATA_RDY” naming and deserves verification against hardware semantics.

## `sources/bpf-next/drivers/iio/temperature/mlx90635.c`
- **Purpose:** Regmap-based IIO driver for MLX90635, with live-register access for measurements and a separate cached EEPROM regmap for calibration constants.
- **Key symbols:** Dual regmaps `regmap`/`regmap_ee`; `mlx90635_wakeup()` powers EEPROM, syncs cache, and preloads calibration fields; `mlx90635_calc_ambient()/calc_object()` run fixed-point conversion using EEPROM coefficients; `mlx90635_write_raw()` exposes emissivity and refresh-rate control.
- **Dependencies:** I2C/regmap, regulator `vdd`, runtime PM, IIO, `math64`, `iopoll`.
- **Integration role:** Probe enables power, warms up/caches EEPROM, validates DSP version bits from `EE_VERSION`, then exposes ambient/object processed temperatures plus sampling-frequency control.
- **Risks / study notes:** EEPROM is treated as read-only cached state after wakeup; if firmware or another agent rewrites it, this driver will not notice until the next wake path. `pm_runtime_get_sync()` is again not checked in `read_raw()`. The wake sequence is more complex than MLX90632 because calibration access requires explicit EEPROM activation.

## `sources/bpf-next/drivers/iio/temperature/tmp006.c`
- **Purpose:** TI TMP006 IIO driver exposing raw thermopile voltage and ambient temperature, with optional IRQ-driven triggered-buffer support.
- **Key symbols:** `tmp006_read_measurement()` polls `TMP006_CONFIG_DRDY`; `tmp006_freqs` maps conversion-rate bits to `sampling_frequency`; `tmp006_trigger_handler()` pushes voltage/temp samples into the IIO buffer.
- **Dependencies:** SMBus word-data support, optional IRQ, IIO direct mode plus triggered buffer/trigger consumer APIs.
- **Integration role:** Probe verifies manufacturer/device IDs, powers the sensor up if needed, optionally creates a private trigger when `client->irq` is present, and always installs a triggered buffer.
- **Risks / study notes:** Direct reads busy-wait up to ~5 seconds (`50 * 100 ms`) for data ready. Buffered reads use raw `i2c_smbus_read_word_data()` while direct reads use swapped access; that matches the big-endian scan type but is easy to misread. Cleanup always powers the chip down.

## `sources/bpf-next/drivers/iio/temperature/tmp007.c`
- **Purpose:** TI TMP007 driver for ambient/object temperatures plus threshold-event reporting via ALERT/IRQ.
- **Key symbols:** `tmp007_read_temperature()` waits for conversion-ready status before reading object temperature; `tmp007_interrupt_handler()` maps status flags to IIO threshold events; `tmp007_write_event_config()` and `tmp007_write_thresh()` manage per-channel alert mask/limits.
- **Dependencies:** SMBus word-data, optional threaded IRQ, IIO raw/scale/event interfaces.
- **Integration role:** Probe identifies the device, enables conversions/alert/transient correction, enables all four threshold sources in `STATUS_MASK`, optionally registers an IRQ handler, and exposes event controls through IIO.
- **Risks / study notes:** Threshold registers are handled in coarse 0.5°C units via a 7-bit shift, separate from the normal 0.03125°C raw scale. The status polling condition in `tmp007_read_temperature()` uses `!(DATA_VALID)`, which is non-obvious and worth cross-checking against the datasheet.

## `sources/bpf-next/drivers/iio/temperature/tmp117.c`
- **Purpose:** Minimal TMP116/TMP117 temperature driver, with TMP117-only temperature-offset (`calibbias`) support.
- **Key symbols:** `struct tmp11x_info` selects channel layout by detected device ID; `tmp117_read_raw()` serves raw temp, scale, and optional `CALIBBIAS`; `tmp117_write_raw()` writes `TMP117_REG_TEMP_OFFSET`.
- **Dependencies:** SMBus word-data, regulator `vcc`, IIO direct mode.
- **Integration role:** Probe enables power, waits 1.5 ms, reads `TMP117_REG_DEVICE_ID`, falls back to DT/ID match data if unknown, then registers either TMP116 or TMP117 channel definitions.
- **Risks / study notes:** `data->calibbias` starts at 0 rather than reading the device register, so the “skip identical write” optimization only reflects driver state, not hardware state. `CALIBBIAS` ignores `val2` entirely and clamps only the integer portion.

## `sources/bpf-next/drivers/iio/temperature/tsys01.c`
- **Purpose:** TSYS01 temperature driver built on shared Measurement-Specialties I2C helper callbacks.
- **Key symbols:** `struct tsys01_dev` stores helper function pointers; `tsys01_read_temperature()` runs conversion and applies the PROM-based polynomial; `tsys01_read_prom()` loads and logs all eight PROM words.
- **Dependencies:** IIO core, mutex, shared `ms_sensors_i2c` helper API from `../common/ms_sensors/`.
- **Integration role:** Probe resets the device, reads PROM calibration, validates it, then exposes one processed temperature channel in milli-Celsius.
- **Risks / study notes:** `tsys01_crc_valid()` visibly sums `n_prom[0]` on every iteration instead of `n_prom[cnt]`; that logic looks suspect and is the first thing to re-check. Temperature conversion is serialized with a mutex because conversion/read is multi-step.

## `sources/bpf-next/drivers/iio/temperature/tsys02d.c`
- **Purpose:** TSYS02D driver using the same Measurement-Specialties helper library, exposing processed temperature and configurable sampling/resolution.
- **Key symbols:** `tsys02d_samp_freq[]` maps `res_index` to advertised sample frequencies; `tsys02d_read_raw()/write_raw()` forward temperature reads and resolution writes to helper functions; `battery_low` is exposed as a custom IIO device attribute.
- **Dependencies:** IIO, shared `ms_sensors_i2c` helper routines, SMBus block/write-byte support.
- **Integration role:** Probe allocates generic `ms_ht_dev`, resets the chip, reads/logs the serial number, and registers a single temp channel plus sampling-frequency sysfs support.
- **Risks / study notes:** “Sampling frequency” here is really a proxy for sensor resolution/latency selection. No OF match table is visible in this file, so binding appears I2C-ID based only in this subset.

## `sources/bpf-next/drivers/iio/test/Kconfig`
- **Purpose:** Kconfig entries for standalone IIO KUnit tests.
- **Key symbols/config:** `IIO_GTS_KUNIT_TEST`, `IIO_RESCALE_KUNIT_TEST`, `IIO_FORMAT_KUNIT_TEST`, `IIO_MULTIPLY_KUNIT_TEST`; all default to `KUNIT_ALL_TESTS`, with helper-specific dependencies/selects.
- **Dependencies:** `KUNIT`, plus `IIO_RESCALE` or `IIO_GTS_HELPER` where needed.
- **Integration role:** Controls whether each test object in `drivers/iio/test/` is built as builtin/module under KUnit.
- **Risks / study notes:** Comments ask for alphabetical order, but the visible entry order does not strictly follow that; maintenance drift is already present.

## `sources/bpf-next/drivers/iio/test/Makefile`
- **Purpose:** Build wiring for IIO KUnit tests.
- **Key symbols/config:** `obj-$(CONFIG_IIO_*_KUNIT_TEST)` lines map config symbols to `iio-test-*.o`; `CFLAGS_iio-test-format.o += $(DISABLE_STRUCTLEAK_PLUGIN)` disables the structleak plugin for one test.
- **Dependencies:** Kbuild config symbols from the companion `Kconfig`.
- **Integration role:** Adds test objects into the kernel build when enabled.
- **Risks / study notes:** Ordering comment again says alphabetical, but the object list is not fully alphabetized. The one-off CFLAGS tweak suggests `iio-test-format.c` interacts with compiler/plugin behavior in a way other tests do not.

## `sources/bpf-next/drivers/iio/test/iio-test-format.c`
- **Purpose:** KUnit coverage for `iio_format_value()`.
- **Key symbols:** `IIO_TEST_FORMAT_EXPECT_EQ` checks both returned length and rendered string; tests cover `IIO_VAL_INT`, fixed-point micro/nano/dB, fractional, fractional-log2, multiple values, and 64-bit integer formatting.
- **Dependencies:** KUnit, `linux/iio/iio.h`.
- **Integration role:** Verifies IIO sysfs formatting semantics that many sensor drivers rely on indirectly.
- **Risks / study notes:** Coverage is output-oriented only; there are no invalid-input/error-path tests. The cases are a good compact catalog of expected text formatting for every common `IIO_VAL_*` flavor.

## `sources/bpf-next/drivers/iio/test/iio-test-gts.c`
- **Purpose:** KUnit tests for gain-time-scale helper APIs in `iio-gts-helper`.
- **Key symbols:** Unsorted `gts_test_gains`/`gts_test_itimes` intentionally exercise helper-side sorting; tests cover initialization validation, gain selection from scale/time, recomputing gain across integration-time changes, closest-gain lookup, total-gain-to-scale conversion, and availability tables.
- **Dependencies:** KUnit device helpers, `linux/iio/iio-gts-helper.h`.
- **Integration role:** Protects helper logic used by light-sensor drivers that expose scale as combined hardware gain × integration time.
- **Risks / study notes:** Static global `gts` is reused across cases, so tests rely on helper init fully reinitializing state. Invalid-table tests are useful because the helper rejects negative entries and 32-bit product overflow.

## `sources/bpf-next/drivers/iio/test/iio-test-multiply.c`
- **Purpose:** KUnit coverage for `iio_multiply_value()`.
- **Key symbols:** Helper-style test functions run the same assertions with positive and negative multipliers across `IIO_VAL_INT`, `INT_PLUS_MICRO/NANO`, `FRACTIONAL`, and `FRACTIONAL_LOG2`.
- **Dependencies:** KUnit, `linux/iio/consumer.h`, `math64`.
- **Integration role:** Guards a utility used when converting scaled IIO values into integer results.
- **Risks / study notes:** Tests check sign handling and representation decoding, but not overflow/error returns. All expected outputs collapse to `IIO_VAL_INT`, so format-preserving behavior is not under test.

## `sources/bpf-next/drivers/iio/test/iio-test-rescale.c`
- **Purpose:** Parameterized KUnit tests for `rescale_process_scale()` and `rescale_process_offset()`.
- **Key symbols:** `struct rescale_tc_data` describes each case; `KUNIT_ARRAY_PARAM` generates descriptive parameter sets; helper routines convert formatted strings back to nano-units to compare relative error.
- **Dependencies:** KUnit, `linux/iio/afe/rescale.h`, formatting/parsing helpers from IIO core.
- **Integration role:** Verifies that the rescale helper handles multiple input representation types, very small scales, sign corner cases, decimal overflow, and large-value arithmetic.
- **Risks / study notes:** Scale tests compare by reformatting to strings and parsing back, so they validate the full rescale+format pipeline rather than raw intermediate integers. Offset expectations are sometimes intentionally truncated integer strings, reflecting current helper behavior rather than exact analytic values.

## `sources/bpf-next/drivers/iio/trigger/Kconfig`
- **Purpose:** Kconfig menu for standalone IIO trigger drivers.
- **Key symbols/config:** `IIO_HRTIMER_TRIGGER`, `IIO_INTERRUPT_TRIGGER`, `IIO_STM32_LPTIMER_TRIGGER`, `IIO_STM32_TIMER_TRIGGER`, `IIO_TIGHTLOOP_TRIGGER`, `IIO_SYSFS_TRIGGER`.
- **Dependencies:** Most rely on `IIO_SW_TRIGGER` or platform-specific MFD symbols; `IIO_SYSFS_TRIGGER` selects `IRQ_WORK`.
- **Integration role:** Lets the kernel build optional generic or SoC-specific trigger sources consumable by IIO devices.
- **Risks / study notes:** The menu mixes software-only and hardware-backed triggers, so dependency shape matters when trimming kernel size or minimizing trigger surfaces.

## `sources/bpf-next/drivers/iio/trigger/Makefile`
- **Purpose:** Build mapping for standalone trigger modules.
- **Key symbols/config:** Each `CONFIG_IIO_*_TRIGGER` selects its corresponding object file.
- **Dependencies:** Kbuild + config symbols from the trigger Kconfig.
- **Integration role:** Produces loadable/builtin trigger providers such as `iio-trig-hrtimer`, `iio-trig-interrupt`, and STM32 timer triggers.
- **Risks / study notes:** Ordering comment is respected better here than in some neighboring Makefiles; this file is mainly wiring, not behavior.

## `sources/bpf-next/drivers/iio/trigger/iio-trig-hrtimer.c`
- **Purpose:** Software trigger driven by a periodic high-resolution timer.
- **Key symbols:** `struct iio_hrtimer_info` stores trigger, timer, frequency tuple, and computed period; `sampling_frequency` sysfs attr is parsed with `iio_str_to_fixpoint()`; `iio_hrtimer_trig_handler()` polls the trigger and re-arms the timer.
- **Dependencies:** hrtimer API, IIO trigger and software-trigger frameworks.
- **Integration role:** Creates dynamically instantiated software triggers named by the sw-trigger core, with per-trigger programmable rate.
- **Risks / study notes:** Frequency changes update `info->period` without extra locking; hrtimer callbacks will observe the new value on the next forward. Frequency is stored as `{Hz, uHz}` and parsed in mHz, so unit conversions are compact but easy to misread.

## `sources/bpf-next/drivers/iio/trigger/iio-trig-interrupt.c`
- **Purpose:** Generic platform-driver wrapper that turns an IRQ resource into an IIO trigger.
- **Key symbols:** `iio_interrupt_trigger_probe()` allocates a trigger named `irqtrig%d`, requests the IRQ with the platform-supplied trigger flags, and registers it; ISR `iio_interrupt_trigger_poll()` just calls `iio_trigger_poll()`.
- **Dependencies:** platform resources, IRQ core, IIO trigger core.
- **Integration role:** Lets non-IIO platform devices or board code expose a bare interrupt as a reusable trigger source.
- **Risks / study notes:** The trigger has no extra validation or rate control; behavior is entirely edge/level-driven by the underlying IRQ line. IRQs are requested as shared.

## `sources/bpf-next/drivers/iio/trigger/iio-trig-loop.c`
- **Purpose:** Experimental software trigger that polls consumers in a tight kernel thread loop.
- **Key symbols:** `iio_loop_thread()` repeatedly calls `iio_trigger_poll_nested()` until stop; `iio_loop_trigger_set_state()` starts/stops the kthread.
- **Dependencies:** kthread/freezer APIs, IIO sw-trigger framework.
- **Integration role:** Provides a “sample as fast as possible” trigger for devices that can tolerate lower-half-only processing.
- **Risks / study notes:** The file explicitly warns about CPU cost and incomplete safety around top-half users. There is no throttling other than scheduler pressure, so it is intentionally aggressive.

## `sources/bpf-next/drivers/iio/trigger/iio-trig-sysfs.c`
- **Purpose:** User-managed trigger provider where triggers are created/removed and fired through sysfs.
- **Key symbols:** Global `iio_sysfs_trig_list`; control device `iio_sysfs_trigger` with `add_trigger`/`remove_trigger`; per-trigger `trigger_now` attribute queues `irq_work` that calls `iio_trigger_poll()`.
- **Dependencies:** IIO bus/trigger core, sysfs device model, `irq_work`, global list/mutex management.
- **Integration role:** Acts as a manual trigger injection tool for testing and simple orchestration without hardware timing.
- **Risks / study notes:** Lifetime is hand-managed with both module refs and a global linked list. Trigger IDs are user-chosen and must be unique. Polling is asynchronous via `irq_work`, so sysfs writes only queue the trigger.

## `sources/bpf-next/drivers/iio/trigger/stm32-lptimer-trigger.c`
- **Purpose:** Registers STM32 low-power timer outputs/channels as IIO hardware triggers.
- **Key symbols:** `stm32_lptim_cfg` selects trigger-name tables per SoC family; `stm32_lptim_validate_device()` only accepts `INDIO_HARDWARE_TRIGGERED` consumers; `stm32_lptim_setup_trig()` allocates and registers each named trigger.
- **Dependencies:** STM32 LPTIM MFD bindings, OF match data, IIO trigger core.
- **Integration role:** Board DT supplies a `reg` index selecting which LPTIM instance’s trigger names should be exposed.
- **Risks / study notes:** This driver only registers triggers; it does not program timer behavior itself. Correct DT `reg` indexing is therefore critical, because it picks a row in the static trigger-name tables.

## `sources/bpf-next/drivers/iio/trigger/stm32-timer-trigger.c`
- **Purpose:** Full STM32 timer-trigger driver: exposes timer TRGO/TRGO2/channel outputs as IIO triggers and, for some instances, exposes the timer counter via the deprecated IIO count interface.
- **Key symbols:** `triggers_table` and SoC-specific `valids_table`; `stm32_timer_start()/stop()` program PSC/ARR/master mode for periodic triggers; sysfs attrs `sampling_frequency`, `master_mode`, and `master_mode_available`; `stm32_counter_*()` implement count/raw/enable/scale access; `is_stm32_timer_trigger()` is exported for cross-driver validation.
- **Dependencies:** Parent STM32 timers MFD (`regmap`, `clk`, `max_arr`), IIO trigger core, IIO enum/ext-info helpers, OF match data.
- **Integration role:** Probe selects trigger/counter behavior by timer index (`reg`) and SoC config, registers all applicable trigger names, and optionally registers an IIO count device that can validate upstream trigger selection.
- **Risks / study notes:** Clock ownership is shared between trigger generation and counter modes through `priv->enabled`, so state transitions are subtle. TRGO2 availability is detected by write-readback probing of `TIM_CR2_MMS2`. MP25 intentionally suppresses the IIO counter-validation path even though trigger names are still registered.

## `sources/bpf-next/drivers/infiniband/Kconfig`
- **Purpose:** Top-level Kconfig menu for the InfiniBand/RDMA subsystem and its major feature families.
- **Key symbols/config:** `INFINIBAND`, `INFINIBAND_USER_MAD`, `INFINIBAND_USER_ACCESS`, `INFINIBAND_USER_MEM`, `INFINIBAND_ON_DEMAND_PAGING`, `INFINIBAND_ADDR_TRANS`, `INFINIBAND_ADDR_TRANS_CONFIGFS`, plus `source` inclusions for HW/SW/ULP drivers.
- **Dependencies:** Core networking, MMU for userspace verbs, optional configfs/HMM/MMU notifier pieces for advanced features.
- **Integration role:** Defines the subsystem feature matrix and conditionally includes all provider/upper-layer driver Kconfigs.
- **Risks / study notes:** The `if INFINIBAND_USER_ACCESS || !INFINIBAND_USER_ACCESS` block is effectively always true once `INFINIBAND` is enabled, so it serves more as structure than gating. Userspace support is split between MAD and verbs/CM, which matters when minimizing ABI surface.

## `sources/bpf-next/drivers/infiniband/Makefile`
- **Purpose:** Top-level build composition for the InfiniBand tree.
- **Key symbols/config:** `obj-$(CONFIG_INFINIBAND) += core/ hw/ ulp/ sw/`.
- **Dependencies:** Only `CONFIG_INFINIBAND`.
- **Integration role:** Pulls in core stack, hardware providers, upper-layer protocols, and software transports when the subsystem is enabled.
- **Risks / study notes:** This is pure aggregation; per-feature granularity lives in sub-Makefiles and Kconfig.

## `sources/bpf-next/drivers/infiniband/core/Makefile`
- **Purpose:** Build graph for the RDMA/InfiniBand core and optional userspace/control-plane pieces.
- **Key symbols/config:** `ib_core-y` aggregates core objects; `ib_cm-y`, `iw_cm-y`, `rdma_cm-y`, `rdma_ucm-y`, `ib_umad-y`, `ib_uverbs-y` split protocol/user ABI pieces; config gates add `security.o`, `cgroup.o`, `umem*`.
- **Dependencies:** `CONFIG_INFINIBAND_*`, `CONFIG_SECURITY_INFINIBAND`, `CONFIG_CGROUP_RDMA`, user-memory and ODP options.
- **Integration role:** Produces `ib_core.o`, `ib_cm.o`, `iw_cm.o`, `rdma_cm.o`, `ib_umad.o`, and `ib_uverbs.o` from shared object lists.
- **Risks / study notes:** Many user-visible ABIs are composed here via object lists, so config deltas can materially change exported RDMA userspace behavior. `CFLAGS_cma_trace.o += -I$(src)` is a small but important trace-build customization.

## `sources/bpf-next/drivers/infiniband/core/addr.c`
- **Purpose:** Core RDMA address-resolution engine translating IP/GID inputs into `rdma_dev_addr` data, including source interface selection, L2 destination lookup, and async retry/callback management.
- **Key symbols:** `struct addr_req` tracks in-flight async requests; global `req_list` + ordered `addr_wq` serialize retries; `addr4_resolve()/addr6_resolve()` perform route lookup; `fetch_ha()`/`dst_fetch_ha()`/`ib_nl_ip_send_msg()` resolve destination L2 addresses; `rdma_resolve_ip()` queues async work; `rdma_addr_cancel()` removes pending requests; `roce_resolve_route_from_path()` and `rdma_addr_find_l2_eth_by_grh()` are higher-level helpers.
- **Dependencies:** IPv4/IPv6 routing, neighbour tables, netevent notifier, RDMA netlink LS group, `ib_gid_attr`, `rdma_dev_addr`, SA path records, workqueues, RCU.
- **Integration role:** This is the glue between network routing state and RDMA transport setup. It supports direct neighbour resolution, userspace-assisted IB gateway lookup through RDMA netlink, and local-loopback translation to a usable physical netdevice.
- **Risks / study notes:** Concurrency/lifetime handling is the main complexity: requests are kept on a global list, requeued on `-ENODATA`, completed via callbacks outside the lock, and cancelation relies on removing list ownership before `cancel_delayed_work_sync()`. `resolve_by_gid_attr` temporarily rewrites `addr->net`/`bound_dev_if` from the SGID device and must restore defaults on exit. The immediate-success path still queues work so completion is always async.
