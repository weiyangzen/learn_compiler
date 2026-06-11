## `sources/bpf-next/drivers/media/dvb-frontends/dib8000.h`
- Purpose: public configuration/ops header for the DiB8000 frontend family. It defines the board-supplied wiring, AGC/PLL hooks, GPIO defaults, and the exported attach point.
- Important symbols: `struct dib8000_config` is the main board description. Notable fields are `update_lna`, `agc_control`, AGC/PLL tables, GPIO direction/value/PWM packing macros, MPEG output control (`output_mode`, `enMpegOutput`), diversity-related fields, and `plltable`. `struct dib8000_ops` is the callable API surface for runtime control: PLL/GPIO/I2C/tuner/PID filter/tune-state/slave-frontend management.
- Dependencies: pulls shared types from `dibx000_common.h` and DVB/I2C types transitively through callback signatures.
- Integration role: consumer drivers fill `dib8000_config`, call `dib8000_attach()`, then interact through the returned `dib8000_ops` table or frontend callbacks.
- Risks: many raw pointers in config (`agc`, `pll`, `plltable`) imply lifetime must outlive attach/use. Bitfield `enMpegOutput:1` is ABI-sensitive in C layout terms, though only within kernel build scope. Kconfig-disabled stub returns `NULL` and logs only at runtime.
- Study notes: this file is interface-only; behavior is defined elsewhere. The GPIO PWM macros encode four 4-bit positions into one `u16`.

## `sources/bpf-next/drivers/media/dvb-frontends/dib9000.c`
- Purpose: full Linux DVB frontend driver for DiB9000-family demodulators, including raw register I2C access, firmware boot/mailbox/memory protocol, tuning orchestration, diversity chaining, PID filtering, and exported helper buses.
- Important symbols:
  - `struct dib9000_state`: central runtime state. It holds host I2C info, the shared `dibx000_i2c_master`, synthetic `tuner_adap`/`component_bus`, firmware mailbox/memory locks, cached GPIO/output state, slave frontend array, and deferred PID commands.
  - Register/data access helpers: `dib9000_read16_attr`, `dib9000_write16_attr`, `dib9000_read_word`, `dib9000_write_word`, plus firmware-routed APB bridge helpers for registers `< 1024` once firmware is active.
  - Firmware protocol: `dib9000_fw_boot`, `dib9000_mbx_send_attr`, `dib9000_mbx_get_message_attr`, `dib9000_risc_mem_read/write`, `dib9000_fw_init`, `dib9000_fw_memmbx_sync`.
  - Tuning path: `dib9000_fw_set_channel_head`, `dib9000_fw_set_channel_union`, `dib9000_fw_tune`, `dib9000_set_frontend`, `dib9000_get_frontend`.
  - Exported helpers: `dib9000_get_tuner_interface`, `dib9000_get_component_bus_interface`, `dib9000_get_i2c_master`, `dib9000_set_gpio`, `dib9000_i2c_enumeration`, PID filter helpers, slave frontend helpers.
- Dependencies: Linux I2C/mutex/module APIs, `media/dvb_frontend.h`, `linux/int_log.h`, and shared DiB glue from `dibx000_common.h` / `dib9000.h`.
- Integration role:
  - `dib9000_attach()` allocates state/frontend, initializes shared I2C master adapters, adds two extra adapters, validates chip identity, and does `dib9000_fw_reset()`.
  - Firmware is loaded later by `dib9000_firmware_post_pll_init()`, suggesting attach/reset and firmware init are intentionally separated.
  - Supports up to 6 frontends in diversity mode, with one master frontend coordinating channel discovery and slaves following.
- Risks:
  - Several helpers ignore partial-transfer semantics and coerce failures to generic `-EREMOTEIO`/`-EIO`; debugging real bus faults may be hard.
  - Mailbox cache is tiny (`DIB9000_MSG_CACHE_SIZE == 2`), so bursts of async firmware messages may overflow and be dropped.
  - Tuner/component-bus transfers cap payloads or assume specific message layouts; e.g. `dib9000_tuner_xfer()` truncates each transfer to 16 bytes.
  - `dib9000_attach()` frees `st` on some failures but leaks `fe` on the error path after allocation.
  - `dib9000_write16_attr()` uses a fixed `chunk_size` but always copies into the same staging buffer; correctness depends on synchronous `i2c_transfer()`.
  - Many wait loops are polling with fixed retry counts and no strong timeout reporting.
- Study notes:
  - The driver uses unusual negative internal tune status constants from `dibx000_common.h`, then negates them during tune-result comparison.
  - Once firmware is running, many register accesses are no longer direct I2C but mailbox-mediated APB bridge operations.
  - `to_fw_output_mode()` translates kernel-visible output mode enums into firmware protocol values, which are not the same encoding as register `1795`.
  - `dib9000_fw_get_channel()` and `dib9000_fw_set_channel_union()` are the main translation layer between firmware channel structs and `dtv_property_cache`.

## `sources/bpf-next/drivers/media/dvb-frontends/dib9000.h`
- Purpose: public header for the DiB9000 driver, exposing board config and helper APIs.
- Important symbols: `struct dib9000_config` defines clocks, IF drive strength, bandwidth table pointer, firmware blob pointer/size, GPIO/subband policy, and desired MPEG output mode. The exported API includes attach, I2C enumeration, GPIO control, PID filter control, post-PLL firmware init, slave frontend chaining, alternate I2C adapter access, and component bus speed control.
- Dependencies: shared DiB types from `dibx000_common.h`; frontend/I2C types via signatures.
- Integration role: board/bridge drivers provide `dib9000_config`, attach the demod, optionally enumerate multiple demods on I2C, then use helper accessors for tuner or sideband buses.
- Risks: disabled-Kconfig stubs have slightly different prototype constness for `dib9000_attach()` (`struct dib9000_config *cfg` vs `const struct dib9000_config *cfg`), which is source-compatible but inconsistent.
- Study notes: `DEFAULT_DIB9000_I2C_ADDRESS` is `18`, matching the DiB headers’ convention of storing the 8-bit address form and shifting later.

## `sources/bpf-next/drivers/media/dvb-frontends/dibx000_common.c`
- Purpose: shared implementation of DiB family I2C-master logic. It exposes synthetic Linux `i2c_adapter`s backed by demod registers and optional I2C gating.
- Important symbols:
  - Low-level register access: `dibx000_write_word`, `dibx000_read_word`.
  - I2C engine helpers: `dibx000_master_i2c_write`, `dibx000_master_i2c_read`, `dibx000_is_i2c_done`.
  - Adapter backends: GPIO1/2 master, GPIO3/4 master, gated GPIO6/7, and gated tuner algorithms.
  - Lifecycle: `dibx000_init_i2c_master`, `dibx000_get_i2c_adapter`, `dibx000_reset_i2c_master`, `dibx000_exit_i2c_master`, `dibx000_i2c_set_speed`.
- Dependencies: Linux I2C core, mutexes, modules, and `dibx000_common.h`.
- Integration role: demod drivers such as DiB9000 embed `struct dibx000_i2c_master`, initialize it with device revision/address, and reuse the created child adapters to talk to tuners or other downstream components through the demod.
- Risks:
  - `dibx000_init_i2c_master()` logs adapter-init failures but keeps going; callers may receive a partially initialized master.
  - Read/write helpers serialize on one mutex and reuse small fixed buffers, so concurrency is safe only within this lock discipline.
  - Gated transfer functions reject `num > 32`, mirroring `msg[34]` capacity; callers must not exceed that.
  - Return conventions are mixed: some transfer functions return `0` on failure instead of negative errno.
- Study notes:
  - `base_reg` switches between `1024` and `768` depending on chip revision class.
  - Gated adapters work by prepending an “open gate” register write and appending a “close gate” write around the caller’s I2C messages.

## `sources/bpf-next/drivers/media/dvb-frontends/dibx000_common.h`
- Purpose: shared ABI/header for DiB demodulator-family drivers. It centralizes I2C-master state, band/AGC/PLL config structs, tune-state enums, GPIO/subband descriptors, and demod output mode constants.
- Important symbols:
  - `enum dibx000_i2c_interface` and `struct dibx000_i2c_master` define the synthetic bus abstraction.
  - Hardware config structs: `dibx000_agc_config`, `dibx000_bandwidth_config`.
  - Frontend orchestration enums/constants: `frontend_tune_state`, `FE_STATUS_*`, `FE_CALLBACK_TIME_NEVER`.
  - Bus access flags: `DATA_BUS_ACCESS_MODE_*`.
  - Board control structs: `dibGPIOFunction`, `dibSubbandSelection`.
  - Output/input mode constants such as `OUTMODE_MPEG2_FIFO`, `INPUT_MODE_DIVERSITY`.
- Dependencies: Linux I2C and mutex types are assumed by `struct dibx000_i2c_master`.
- Integration role: this is the type contract joining board configs, family-shared helpers, and chip-specific drivers like DiB8000/9000.
- Risks:
  - `BAND_OF_FREQUENCY()` ordering is nonintuitive and should be read carefully; it depends on ascending comparisons, not named ranges.
  - Several magic-number enums and status codes are driver-private conventions rather than standard DVB API values.
- Study notes: this header is the best map of the DiB family control model; most chip drivers translate between these generic structs/enums and chip-specific firmware/register formats.

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/Kconfig`
- Purpose: Kconfig entry for the Micronas/Trident DRX39XYJ demodulator module.
- Important symbols/configuration: `CONFIG_DVB_DRX39XYJ` is a tristate, depends on `DVB_CORE && I2C`, defaults to module when media subdrivers are not auto-selected.
- Dependencies: Linux media Kconfig framework and I2C/DVB core.
- Integration role: gates compilation of `drx39xyj.o` and controls whether attach stubs in headers return real objects or `NULL`.
- Risks: help text says “tuner module” though the file naming/header context is demodulator-oriented; that can mislead integrators.
- Study notes: no firmware option is declared here despite `drx39xxj_state` storing `const struct firmware *fw`.

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/Makefile`
- Purpose: build recipe for the DRX39XYJ frontend.
- Important symbols/configuration: `drx39xyj-objs := drxj.o`; `obj-$(CONFIG_DVB_DRX39XYJ) += drx39xyj.o`; extra include path points at `drivers/media/tuners/`.
- Dependencies: assumes a `drxj.o` implementation unit outside this prompt and tuner headers in the tuners directory.
- Integration role: packages the demod as a multi-object module archive with one visible constituent here.
- Risks: the forced include path hints at nonlocal header coupling; portability within tree refactors may depend on that directory layout.
- Study notes: only one object is listed, so most behavior likely lives in `drxj.c`.

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drx39xxj.h`
- Purpose: thin public/private header for the DRX39xxJ frontend wrapper.
- Important symbols: `struct drx39xxj_state` holds the upstream `i2c_adapter`, a `drx_demod_instance *`, embedded `dvb_frontend`, an `i2c_gate_open` bit, and firmware handle. `drx39xxj_attach()` is the construction entrypoint.
- Dependencies: Linux DVB frontend headers and the much larger vendor API surface from `drx_driver.h`.
- Integration role: bridges Linux frontend conventions to the vendor DRX driver core instance.
- Risks: state embeds `struct dvb_frontend` directly rather than storing a pointer, so callers must respect allocation lifetime in the implementation. The trailing comment `/* DVB_DUMMY_FE_H */` is stale and misleading.
- Study notes: this file reveals the wrapper is fairly thin; most device logic is expected in the vendor driver layer rather than here.

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drx_dap_fasi.h`
- Purpose: compile-time configuration header for the DRX “Fast Access Sequential Interface” data access protocol over I2C.
- Important symbols/configuration:
  - Address-mode switches: `DRXDAPFASI_LONG_ADDR_ALLOWED`, `DRXDAPFASI_SHORT_ADDR_ALLOWED`.
  - Host transfer-mode switch: `DRXDAP_SINGLE_MASTER`.
  - Chunk-size limits: `DRXDAP_MAX_WCHUNKSIZE`, `DRXDAP_MAX_RCHUNKSIZE`, plus derived minimum enforcement.
  - Protocol flags/macros: `DRXDAP_FASI_RMW`, `DRXDAP_FASI_BROADCAST`, `DRXDAP_FASI_*MASTER`, and address extraction helpers such as `DRXDAP_FASI_ADDR2BLOCK()`.
- Dependencies: includes `drx_driver.h` for basic DRX types/config macros.
- Integration role: shapes how the DRX access layer is compiled, especially permitted address formats and legal I2C chunk sizes.
- Risks:
  - Behavior changes are compile-time, not runtime; mismatched build flags across units could silently desynchronize assumptions.
  - The header intentionally uses `#error` plus invalid statements to hard-stop unsupported settings.
- Study notes: the long comment block is important because it documents exact minimum write sizes under each address/master mode combination; that is directly relevant to any low-level bus debugging.

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drx_driver.h`
- Purpose: large vendor driver API/header defining DRX device abstractions, configuration structs, tuner hooks, data access protocol hooks, capability flags, and many demod/audio/channel enums.
- Important symbols:
  - Host I2C/tuner plumbing: `struct i2c_device_addr`, `drxbsp_i2c_*()` BSP prototypes, `struct tuner_ops`, `struct tuner_instance`.
  - Data access abstraction: `struct drx_access_func` plus typed register/block read/write function pointers.
  - Core demod types: `struct drx_demod_instance`, `struct drx_common_attr`, `struct drx_channel`.
  - Configuration/control payloads: `struct drx_cfg`, `struct drxu_code_info`, `struct drx_filter_info`, many audio/OOB/UIO/MPEG config structs.
  - Compile-time knobs: `DRXDAP_SINGLE_MASTER`, `DRXDAP_MAX_WCHUNKSIZE`, `DRXDAP_MAX_RCHUNKSIZE`.
  - Stringification and attribute macros: `DRX_STR_*`, `DRX_ATTR_*`, `DRX_SET_*` / `DRX_GET_*`.
- Dependencies: Linux kernel types, errno, I2C. It also assumes an external `drx_ctrl()` control API, but that function is not declared in the visible excerpt.
- Integration role: this is the contract layer between Linux wrapper code, vendor demod core, tuner glue, BSP I2C routines, and any access-protocol implementation such as FASI.
- Risks:
  - Extremely broad header surface increases compile coupling and namespace pollution.
  - Many comments and macros imply legacy portability assumptions; some references appear stale or inconsistent, e.g. `DRX_ATTR_MICROCODE(d)` points to `my_common_attr->microcode`, but the visible struct field is `microcode_file`.
  - Function-pointer-heavy design makes control flow opaque without implementation sources.
  - Several enums use `DRX_UNKNOWN`/`DRX_AUTO` sentinel values in-band; consumers must validate before indexing or programming hardware.
- Study notes:
  - This file is effectively the schema for the vendor stack. Reading it gives the data model even without implementation.
  - `drx_common_attr` is the densest integration struct: firmware metadata, clocking, MPEG config, scan state, tuner state, power mode, and current channel all live there.

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drx_driver_version.h`
- Purpose: generated version metadata header for the DRX driver package.
- Important symbols/configuration: `VERSION_MAJOR 1`, `VERSION_MINOR 0`, `VERSION_PATCH 56`; optional register-table exports behind `_REGISTERTABLE_`.
- Dependencies: only optional `registertable.h` when `_REGISTERTABLE_` is defined.
- Integration role: compile-time version tagging for the vendor driver bundle.
- Risks: generated file with hardcoded provenance from 2010; version numbers may not reflect downstream kernel integration changes.
- Study notes: no runtime logic here; this is pure metadata and optional symbol declaration scaffolding.
