## `sources/bpf-next/drivers/hwmon/nct6683.c`
- Purpose: standalone platform hwmon driver for NCT6683D/NCT6686D/NCT6687D eSIO chips, using Super-I/O discovery plus EC-style indexed I/O to expose voltage, temperature, fan, PWM, beep, and chassis-intrusion sysfs nodes.
- Important symbols/config: `force` module param bypasses customer-ID allowlist; `nct6683_mon_label[]` is the source map for all monitor channels; `nct6683_setup_sensors()` converts 32 monitor slots into dynamic `temp_*` and `in_*` arrays; `nct6683_setup_fans()` derives `have_fan`/`have_pwm`; `nct6683_create_attr_group()` generates sysfs attributes from templates.
- Dependencies: direct port I/O (`inb/outb`), platform device registration, hwmon sysfs templates, ACPI resource-conflict checking, and PM hooks. No regmap layer here; reads/writes are hand-coded with page/index/data registers.
- Integration role: self-discovers chips at `0x2e/0x4e`, creates a platform device per match, initializes monitoring, then registers hwmon groups sized from runtime hardware configuration and board/customer quirks.
- Risks: many behaviors are customer-ID specific, and Intel boards intentionally hide limits with unknown encoding; sysfs visibility depends on template-array order comments staying in sync; probe can force-enable the logical device or unknown customer IDs.
- Study notes: the cache is a 1-second `valid/last_updated` snapshot under `update_lock`; PM only preserves `NCT6683_HWM_CFG`; visible bug/risk in `show_in_reg()` because scaling uses `data->in_index[index]` instead of the voltage source (`data->in_src[nr]`), so special 32 mV channels like `VCC/VSB/VBAT` appear mis-scaled.

## `sources/bpf-next/drivers/hwmon/nct6694-hwmon.c`
- Purpose: hwmon frontend for NCT6694 accessed through an MFD USB transport, exposing 16 voltage, 26 temperature, 10 fan, and 10 PWM channels via the generic hwmon `read/write/is_visible` API.
- Important symbols/config: packed transport payloads (`nct6694_hwmon_control`, `nct6694_hwmon_alarm`, `nct6694_pwm_control`), report/command offsets like `NCT6694_VIN_IDX()` and `NCT6694_TIN_IDX()`, cached enable/frequency block `hwmon_en`, and the static `nct6694_info[]` channel capability table.
- Dependencies: relies on parent MFD data (`struct nct6694 *`) plus unseen `nct6694_read_msg()`/`nct6694_write_msg()` and `struct nct6694_cmd_header` from `linux/mfd/nct6694.h`; uses hwmon-with-info registration rather than manual sysfs templates.
- Integration role: probe allocates small scratch buffers (`rpt` and `msg` unions), snapshots the hwmon control block, forces alarm mode to `NCT6694_HWMON_REALTIME_IRQ`, then serves sysfs reads/writes by issuing USB messages on demand under a mutex.
- Risks: every limit/alarm read pulls the full alarm structure, so latency is transport-bound; the driver actively changes alarm mode at probe; channel enable state is cached in `hwmon_en`, so out-of-band firmware changes are not automatically re-read.
- Study notes: voltage uses simple 16 mV units, temperatures decode an 11-bit signed 8.3-style format, fan limits are big-endian 16-bit, and a visible robustness bug exists in `nct6694_temp_write()` for `hwmon_temp_max_hyst` because it ignores the return value from `nct6694_read_msg()` before using the buffer.

## `sources/bpf-next/drivers/hwmon/nct6775-core.c`
- Purpose: shared core for the NCT6106/NCT6116/NCT677x/NCT679x family, containing chip tables, register-format knowledge, sensor discovery, caching, conversions, sysfs template generation, and most read/write policy.
- Important symbols/config: huge per-chip register/label tables, exported helpers `nct6775_reg_is_word_sized()`, `nct6775_update_device()`, `nct6775_probe()`, conversion helpers for fan/voltage/temp, and the template-group machinery used to build `in`, `fan`, `temp`, `tsi_temp`, and `pwm` attribute sets.
- Dependencies: depends on `nct6775.h` for the shared device struct and transport hooks, `lm75.h` for temp encoding, and a regmap backend supplied by platform or I2C transports; exports symbols in namespace `HWMON_NCT6775`.
- Integration role: `nct6775_probe()` is the central bring-up path. It binds chip-specific register tables into `struct nct6775_data`, discovers active temperature sources, optionally remaps unused monitor slots for fan-control sensors, initializes hardware, then registers all hwmon groups.
- Risks: this file is table-heavy and behavior changes depend on exact register assignments; many `is_visible()` paths depend on attribute-array order comments remaining exact; probe is not purely observational because `add_temp_sensors()` and init paths may reprogram temp-source or fan-divider related registers.
- Study notes: caching is centralized in `nct6775_update_device()` with a ~1.5 second refresh window; read-only transports are supported via `nct6775_attr_mode()` but the core still attempts writes during probe/init, which matters for the I2C backend’s dummy writer; fan handling differs sharply by chip (`8/13/16-bit` counters vs direct RPM).

## `sources/bpf-next/drivers/hwmon/nct6775-i2c.c`
- Purpose: read-only I2C transport for the same NCT6775 core, intended for the chip’s “back door” BMC-facing interface where the host may still control the LPC side.
- Important symbols/config: `nct6775_i2c_read()` performs banked SMBus reads and respects `nct6775_reg_is_word_sized()`, `nct6775_i2c_write()` is a deliberate no-op, OF/I2C ID tables map compatible strings to `enum kinds`, and `nct6775_i2c_probe_init()` seeds fan presence and optional TSI channels from DT.
- Dependencies: imports the core namespace from `nct6775-core.c`, uses regmap custom `reg_read/reg_write` callbacks, SMBus byte-data ops, and DT property `nuvoton,tsi-channel-mask`.
- Integration role: constructs `struct nct6775_data`, marks it `read_only`, installs the transport callbacks and a small driver-specific init hook, then hands everything to `nct6775_probe()`.
- Risks: the dummy write path always returns success, so core probe-time writes are silently discarded; sysfs permissions hide writes from users, but internal state can still assume configuration changes succeeded when hardware was untouched.
- Study notes: the only actual mutable bus transaction is bank selection inside `nct6775_i2c_read()`; this file intentionally trades correctness of writes for safety against disturbing the host LPC owner.

## `sources/bpf-next/drivers/hwmon/nct6775-platform.c`
- Purpose: platform/Super-I/O transport for the NCT6775 core, including classic port-I/O access and ASUS WMI/ACPI-based access for boards that hide the hardware monitor behind firmware methods.
- Important symbols/config: `struct nct6775_sio_data` abstracts SIO access methods; `nct6775_find()` detects chips and base addresses; `nct6775_check_fan_inputs()` is the large pinmux/presence heuristic for fan/PWM channels; `nct6775_platform_probe_init()` adds VID, intrusion, and beep-related extras.
- Dependencies: direct I/O, ACPI, DMI, ASUS-specific WMI method IDs, regmap transport callbacks, and the shared core/header. PM suspend/resume stores and restores selected registers and SIO enable state.
- Integration role: module init registers the platform driver, scans `0x2e/0x4e`, optionally switches to WMI transport for whitelisted ASUS boards, allocates platform devices, and delegates sensor registration to `nct6775_probe()`.
- Risks: board support for WMI depends on exact DMI string matching; `force_id` can override hardware detection; the driver may forcibly enable the Super-I/O logical device or unlock NCT6791+ I/O mappings; fan/PWM presence detection is heavily chip- and board-specific and easy to regress.
- Study notes: the file contains two parallel regmap backends (`nct6775_reg_*` for direct I/O and `nct6775_wmi_reg_*` for firmware transport); the “other” attribute group is where `cpu0_vid`, `intrusion*_alarm`, `intrusion*_beep`, and `beep_enable` are attached.

## `sources/bpf-next/drivers/hwmon/nct6775.h`
- Purpose: shared contract between the core and its transports, defining chip enums, fan-control modes, capacity constants, the large `struct nct6775_data`, exported helper prototypes, and a few small inline wrappers.
- Important symbols/config: `enum kinds`, `enum pwm_enable`, resource limits (`NUM_TEMP`, `NUM_FAN`, `NUM_IN`), function pointers for transport-agnostic register access and fan conversion, and bit-base constants like `VIN_ALARM_BASE` / `BEEP_ENABLE_BASE`.
- Dependencies: minimal includes (`linux/types.h`) plus regmap and attribute types assumed by consumers; this header is included by both platform and I2C frontends and by the core.
- Integration role: `struct nct6775_data` is the cross-file state carrier. It holds chip tables, discovered capabilities, cached register values, PM restore state, group pointers, and transport hooks (`driver_init`, `driver_data`, `regmap`, `read_only`).
- Risks: the struct is dense and order-sensitive in practice because many arrays are parallel; `groups[7]` leaves only one trailing NULL slot, so new group types must respect `nct6775_add_attr_group()`’s hard limit.
- Study notes: `nct6775_write_temp()` hides 8-bit vs word-sized temperature encoding, `nct6775_attr_mode()` is the central read-only permission filter, and the exported API surface is intentionally small: probe, update, alarm/beep helpers, and register-size classification.

## `sources/bpf-next/drivers/hwmon/nct7363.c`
- Purpose: I2C hwmon driver for NCT7363/NCT7362, exposing up to 16 fan tach inputs and 16 PWM outputs with topology driven entirely from device tree.
- Important symbols/config: channel-register macros (`NCT7363_REG_FANINX_*`, `NCT7363_REG_FSCPXDUTY()`), bit-construction helpers `PWM_SEL()` and `FANIN_SEL()`, `fanin_mask`/`pwm_mask` runtime capability bitmaps, and `nct7363_init_chip()` which programs function mux and enable registers.
- Dependencies: I2C regmap backend with maple cache and explicit volatile ranges, hwmon-with-info channel tables, and OF child-node parsing of `pwms` plus `tach-ch`.
- Integration role: probe builds masks from DT children, initializes the chip pin/function configuration, then registers generic hwmon callbacks for fan and PWM access.
- Risks: probe is configuration-authoritative, not passive; bad or incomplete DT data causes failure or pinmux reconfiguration; masks are the only visibility control, so wrong DT wiring directly changes exposed sysfs ABI.
- Study notes: fan counters are 13-bit values split across high/low registers and must be latched by reading the high byte first; alarms come from `LSRS`; PWM writes are direct `0..255` duty updates with no higher-level fan-control policy in this file.
