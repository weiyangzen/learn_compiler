## `sources/bpf-next/drivers/auxdisplay/cfag12864b.c`
Purpose: low-level driver for a CFAG12864B graphical LCD layered on top of the `ks0108` controller API, with a software refresh loop that copies a shared bitmap buffer to hardware. Important symbols are exported globals `cfag12864b_buffer`, `cfag12864b_enable()`, `cfag12864b_disable()`, `cfag12864b_isinited()`, module param `cfag12864b_rate`, and the controller-select/data-instruction helpers that build the parallel control state.

Dependencies/integration: requires `ks0108_isinited()` first, allocates a page-backed framebuffer plus a cache, and uses a single-thread workqueue to push changed contents only when `memcmp(cache, buffer)` differs. Risks/study notes: refresh requeues with `HZ / cfag12864b_rate` so zero/invalid rate handling is entirely external; the pixel repacking loop is nontrivial and worth tracing carefully because logical buffer layout differs from the controller/page write order.

## `sources/bpf-next/drivers/auxdisplay/cfag12864bfb.c`
Purpose: exposes the CFAG12864B shared bitmap as a Linux framebuffer device. Key configuration is the fixed/variable fb metadata (`1bpp`, `FB_VISUAL_MONO10`, geometry from `CFAG12864B_*`) and `fb_mmap()` mapping the underlying page with `vm_map_pages_zero()`.

Dependencies/integration: hard depends on `cfag12864b` being initialized and successfully enabled, then self-registers as a synthetic platform driver/device pair. Risks/study notes: `cfag12864b_enable()` is used as an ownership gate, so only one refresher client is intended; probe returns `-EINVAL` by default on many failures, which can hide the specific cause.

## `sources/bpf-next/drivers/auxdisplay/charlcd.c`
Purpose: shared core for character LCDs, providing `/dev/lcd`, escape-sequence parsing, cursor/bookkeeping, temporary backlight flashing, boot/reboot messages, and driver registration helpers. Important symbols are `struct charlcd_priv`, `charlcd_write_char()`, `handle_lcd_special_code()`, `parse_xy()`, exports `charlcd_backlight()`, `charlcd_poke()`, `charlcd_alloc/free()`, `charlcd_register/unregister()`.

Dependencies/integration: concrete LCD drivers supply `struct charlcd_ops`; this core serializes users with a single-open policy and translates terminal-like writes into device ops. Risks/study notes: `the_charlcd` is a global singleton, so the core is not multi-instance; escape handling is stateful and permissive, so malformed sequences are mostly ignored rather than rejected.

## `sources/bpf-next/drivers/auxdisplay/charlcd.h`
Purpose: public interface for character-LCD drivers. It defines state flags, small enums for on/off, shifts, font size, line count, `struct charlcd`, and the required/optional `struct charlcd_ops` callbacks.

Dependencies/integration: this header is the contract consumed by `charlcd.c` and backends like `hd44780.c`, `lcd2s.c`, and `panel.c`. Study notes: comments matter here because the core assumes cursor/address side effects around callbacks rather than querying hardware state.

## `sources/bpf-next/drivers/auxdisplay/hd44780.c`
Purpose: GPIO-backed transport driver for HD44780-compatible character LCDs in 4-bit or 8-bit mode. Important symbols are `enum hd44780_pin`, private `struct hd44780`, the GPIO write/strobe helpers, and the two `charlcd_ops` tables that route high-level operations into `hd44780_common`.

Dependencies/integration: reads GPIO lines and display geometry from firmware properties, allocates an `hd44780_common`-based `charlcd`, then registers it through `charlcd_register()`. Risks/study notes: interface width must be exactly 4 or 8 data GPIOs, and the ordering of `enum hd44780_pin` is ABI-relevant to the bulk GPIO array writes.

## `sources/bpf-next/drivers/auxdisplay/hd44780_common.c`
Purpose: protocol- and controller-level logic shared across HD44780 transports, including init sequencing, DDRAM/CGRAM addressing, cursor/display mode management, and custom character programming. Important symbols are the command bit definitions, `hd44780_common_init_display()`, `hd44780_common_gotoxy()`, `hd44780_common_redefine_char()`, and alloc/free helpers.

Dependencies/integration: transport drivers must populate `write_cmd`, `write_data`, and optionally `write_cmd_raw4` in `struct hd44780_common`; `charlcd` core calls into these helpers via `charlcd_ops`. Risks/study notes: several timing assumptions are encoded as sleeps/delays from datasheet minima, and `gotoxy()` relies on `bwidth`/`hwidth` geometry fields that callers must configure correctly.

## `sources/bpf-next/drivers/auxdisplay/hd44780_common.h`
Purpose: shared private header for HD44780-family drivers. It defines defaults for buffer/hardware widths and `struct hd44780_common`, which carries geometry, mode flags, transport function pointers, and backend-private storage.

Dependencies/integration: consumed by `hd44780.c` and `panel.c`, while `charlcd.h` provides the public-facing half. Study notes: `hd44780_common.h` is effectively the transport/controller seam; most bugs in backends will show up as bad initialization of this struct.

## `sources/bpf-next/drivers/auxdisplay/ht16k33.c`
Purpose: multi-function I2C driver for Holtek HT16K33 devices, supporting dot-matrix framebuffer mode, quad 7-seg / 14-seg line-display mode, optional brightness/blink LED class exposure, and optional matrix keypad input. Important symbols are `struct ht16k33_priv`, `ht16k33_initialize()`, `ht16k33_fb_update()`, keypad scan/IRQ code, and the `linedisp` update hooks.

Dependencies/integration: integrates with framebuffer, backlight or LED class, input/matrix-keypad, and `linedisp`; mode is selected from match data (`DISP_MATRIX`, `DISP_QUAD_7SEG`, `DISP_QUAD_14SEG`). Risks/study notes: the framebuffer updater only writes the changed contiguous region between first/last diff, keypad debounce happens in the threaded IRQ loop, and workqueue behavior differs by display type.

## `sources/bpf-next/drivers/auxdisplay/img-ascii-lcd.c`
Purpose: driver for several simple ASCII LCD implementations on MIPS boards, abstracting board-specific write mechanisms behind `linedisp`. Important symbols are `struct img_ascii_lcd_config`, `struct img_ascii_lcd_ctx`, and the three update functions `boston_update()`, `malta_update()`, `sead3_update()`.

Dependencies/integration: match data selects whether writes go to MMIO or a syscon `regmap`, then `linedisp_register()` provides the user-facing display interface. Risks/study notes: SEAD3 has explicit busy-poll sequencing across CPLD/LCD state machines; Boston uses raw width-dependent MMIO writes and assumes native 32/64-bit platform support.

## `sources/bpf-next/drivers/auxdisplay/ks0108.c`
Purpose: very small controller/transport layer for KS0108 LCD controllers over a parallel port. Important symbols are module params `ks0108_port` and `ks0108_delay`, exported command helpers (`ks0108_writedata`, `ks0108_writecontrol`, `ks0108_displaystate`, `ks0108_startline`, `ks0108_address`, `ks0108_page`), and `ks0108_isinited()`.

Dependencies/integration: claims a matching parport exclusively and exports raw controller operations for higher-level drivers like `cfag12864b`. Risks/study notes: control bits are XOR-adjusted because of the parallel-port inversion logic, and the file intentionally does not serialize per-byte accesses, pushing locking responsibility upward.

## `sources/bpf-next/drivers/auxdisplay/lcd2s.c`
Purpose: character-LCD backend for Modtronix LCD2S devices over I2C. Important symbols are the command byte definitions, `lcd2s_wait_buf_free()` polling `LCD2S_CMD_READ_STATUS`, transport helpers for byte/block sending, and the `lcd2s_ops` table implementing `charlcd_ops`.

Dependencies/integration: uses the generic `charlcd` core, firmware properties for height/width, and I2C SMBus/master-send operations. Risks/study notes: most ops ignore transport return values after issuing commands, so write failures are often not propagated; buffer-space polling is central because the device has a bounded internal command FIFO.

## `sources/bpf-next/drivers/auxdisplay/line-display.c`
Purpose: generic core for fixed-width line displays exported through sysfs rather than `/dev`, including message storage, scrolling via timer, optional 7-seg/14-seg mapping tables, and both direct attachment and child-device registration modes. Important symbols are `linedisp_display()`, `linedisp_scroll()`, sysfs attrs `message`, `num_chars`, `scroll_step_ms`, `map_seg7`, `map_seg14`, plus `linedisp_attach/detach/register/unregister`.

Dependencies/integration: backends provide `linedisp_ops->update` and optionally `get_map_type`; several auxdisplay drivers (`ht16k33`, `img-ascii-lcd`, `max6959`, `seg-led-gpio`) build on this. Risks/study notes: `update()` is documented as non-sleeping yet some backends defer actual I/O through workqueues; attachment tracking uses a global list keyed by `struct device *`, so lifecycle correctness matters.

## `sources/bpf-next/drivers/auxdisplay/line-display.h`
Purpose: public API for the line-display core. It defines mapping types, `struct linedisp_map`, `struct linedisp_ops`, `struct linedisp`, and the attach/register entry points.

Dependencies/integration: the header ties segment-mapping helpers (`map_to_7segment.h`, `map_to_14segment.h`) to a generic display abstraction used by several simple display drivers. Study notes: `linedisp->buf` is the current visible window, while `message` can be longer and is managed by the core.

## `sources/bpf-next/drivers/auxdisplay/max6959.c`
Purpose: I2C/regmap driver for MAX6958/6959 four-digit 7-segment controllers using the `linedisp` core. Important symbols are `max6959_disp_update()`, `max6959_enable()`, regmap config, PM suspend/resume hooks, and segment remapping through `bitrev8(map_to_seg7()) >> 1`.

Dependencies/integration: registers a 4-character `linedisp`, powers the device on through `REG_CONFIGURATION`, and uses delayed work so `linedisp` updates stay nonblocking. Risks/study notes: hardware initialization is intentionally minimal here, so defaults outside `REG_CONFIGURATION` are assumed; the bit-reversal/shift is datasheet-specific and easy to break if segment ordering changes.

## `sources/bpf-next/drivers/auxdisplay/panel.c`
Purpose: legacy combined parallel-port front-panel driver for both LCD and keypad, with extensive module-parameter-based wiring/profiles. Important symbols are the port-pin conversion machinery (`pin_to_bits`, `lcd_bits`, `bits` bitmap), keypad scan/debounce state machine, multiple keypad profiles, and the embedded HD44780 transport implementations used through `charlcd`/`hd44780_common`.

Dependencies/integration: claims a parport device, optionally registers `/dev/lcd` via `charlcd_register()` and `/dev/keypad` via `misc_register()`, and uses a timer for keypad polling and LCD backlight poke behavior. Risks/study notes: this file is highly stateful, singleton-oriented, and explicitly calls its init/deinit “dirty”; profile/module-param precedence and parallel-port electrical inversion rules are the main things to trace.

## `sources/bpf-next/drivers/auxdisplay/seg-led-gpio.c`
Purpose: minimal GPIO-driven single-character 7-segment display driver. Important symbols are `struct seg_led_priv`, `seg_led_update()`, and the `linedisp_ops` that schedule immediate delayed work.

Dependencies/integration: depends on a GPIO array named `"segment"` with 7 or 8 descriptors and exposes one-character output through `linedisp_register()`. Risks/study notes: decimal point support is not implemented even if 8 GPIOs exist; segment ordering is entirely delegated to the default/custom `seg7` mapping.

## `sources/bpf-next/drivers/base/Kconfig`
Purpose: top-level configuration menu for generic driver-core features. Important knobs visible here include `AUXILIARY_BUS`, `DEVTMPFS` and related mount/safety options, `ALLOW_DEV_COREDUMP`/`DEV_COREDUMP`, `DEBUG_DRIVER`, `DEBUG_DEVRES`, `GENERIC_ARCH_TOPOLOGY`, `GENERIC_ARCH_NUMA`, and inclusion of sub-Kconfig trees like firmware loader and regmap.

Integration role: this file is the build-time gate for several source files in this work item, especially `auxiliary.c`, `auxiliary_sysfs.c`, `arch_numa.c`, and `arch_topology.c`. Study notes: defaults matter here because many features are silently built in (`AUXILIARY_BUS` bool, `DEV_COREDUMP` via `WANT_DEV_COREDUMP`, topology/NUMA opt-ins).

## `sources/bpf-next/drivers/base/Makefile`
Purpose: object list and conditional build rules for `drivers/base/`. Important entries here are `obj-$(CONFIG_AUXILIARY_BUS) += auxiliary.o` plus `auxiliary_sysfs.o` under `CONFIG_SYSFS && CONFIG_MODULES`, `obj-$(CONFIG_GENERIC_ARCH_TOPOLOGY) += arch_topology.o`, and `obj-$(CONFIG_GENERIC_ARCH_NUMA) += arch_numa.o`.

Integration role: this is the concrete build linkage between the Kconfig flags above and the driver-core compilation units in this subset. Study notes: `ccflags-$(CONFIG_DEBUG_DRIVER) := -DDEBUG` is the main per-file debug injection visible here.

## `sources/bpf-next/drivers/base/arch_numa.c`
Purpose: generic NUMA initialization and CPU/node mapping support used by architectures opting into `GENERIC_ARCH_NUMA`. Important symbols are `cpu_to_node_map`, `node_to_cpumask_map`, `arch_numa_init()`, `dummy_numa_init()`, `numa_init()`, and helpers for early CPU/node association and percpu setup.

Dependencies/integration: consumes memblock, ACPI NUMA or OF NUMA init paths, and populates node masks / `NODE_DATA()` used broadly by the memory scheduler core. Risks/study notes: failure handling falls back to a single fake node covering all DRAM; command-line `numa=off` and `numa=fake=` behavior is parsed very early and changes later topology semantics.

## `sources/bpf-next/drivers/base/arch_topology.c`
Purpose: generic CPU topology, capacity, and frequency-invariance infrastructure. Important symbols are per-CPU `sft_data`, `arch_freq_scale`, `hw_pressure`, `cpu_topology[]`, topology parsers for OF/ACPI, and helpers like `topology_set_scale_freq_source()`, `topology_update_hw_pressure()`, `update_siblings_masks()`, `init_cpu_topology()`.

Dependencies/integration: hooks into cpufreq, ACPI CPPC, OF cpu-map parsing, scheduler domain rebuilding, cacheinfo, and NUMA masks from elsewhere in the driver core. Risks/study notes: this file mixes early-boot discovery with runtime updates, so partial topology/capacity parses are explicitly discarded on error to avoid inconsistent scheduler state.

## `sources/bpf-next/drivers/base/attribute_container.c`
Purpose: legacy driver-core utility for attaching class devices/attributes to matching devices without embedding storage in every device. Important symbols are `struct internal_container`, registration APIs, `attribute_container_add_device/remove_device()`, trigger helpers, and add/remove attribute helpers.

Dependencies/integration: relies on `struct attribute_container` callbacks from public headers and driver-core device/class infrastructure from `base.h`. Risks/study notes: matching and iteration are global under a mutex, and several comments flag awkward iterator-break behavior; callers need to understand the two-phase add/remove patterns.

## `sources/bpf-next/drivers/base/auxiliary.c`
Purpose: implementation of the auxiliary bus, including matching, uevents, probe/remove/shutdown plumbing, and helper APIs for creating/registering auxiliary devices and drivers. Important symbols are `auxiliary_bus_type`, `auxiliary_match_id()`, `auxiliary_device_init()`, `__auxiliary_device_add()`, `__auxiliary_driver_register()`, `auxiliary_device_create/destroy()`.

Dependencies/integration: gated by `CONFIG_AUXILIARY_BUS`, this provides the bus-level contract used by subsystems that split a parent device into logical child devices without a physical bus binding. Risks/study notes: device/driver names encode `modname.name.id` and matching intentionally ignores the trailing numeric instance; lifetime rules are strict because init/add and delete/uninit are separate phases.

## `sources/bpf-next/drivers/base/auxiliary_sysfs.c`
Purpose: optional sysfs support for exposing IRQ numbers under auxiliary devices. Important symbols are `struct auxiliary_irq_info`, `auxiliary_irq_dir_prepare()`, `auxiliary_device_sysfs_irq_add()`, and `auxiliary_device_sysfs_irq_remove()`.

Dependencies/integration: depends on `auxiliary_device` carrying a `sysfs` sub-structure with a mutex, XArray, and `irq_dir_exists`; built only when the auxiliary bus sysfs support is enabled by Makefile conditions. Risks/study notes: callers must ensure uniqueness and balanced add/remove per IRQ; attributes are data-less filenames, so the value is encoded entirely by the filename.

## `sources/bpf-next/drivers/base/base.h`
Purpose: internal header for `drivers/base/`, defining private core data structures and helper declarations not meant for external drivers. Important symbols include `struct subsys_private`, `struct driver_private`, `struct device_private`, many bus/device-driver helper prototypes, and small inline helpers like `device_set_driver()`.

Dependencies/integration: this is the glue header shared by driver-core implementation files such as `attribute_container.c` and `auxiliary.c`. Study notes: many fields here are lifecycle- and locking-sensitive; anything touching these structs outside `drivers/base/` would be violating the intended layering.
