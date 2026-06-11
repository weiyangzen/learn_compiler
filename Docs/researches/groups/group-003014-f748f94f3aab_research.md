## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik-db8500.c`
- DB8500 SoC data file for the Nomadik pinctrl core. It is almost entirely declarative: pin numbers, human-readable pin names, mux groups, function-to-group mappings, and PRCM-backed Alternate-Cx metadata.
- Important symbols are `nmk_db8500_pins[]`, `nmk_db8500_groups[]`, `nmk_db8500_functions[]`, `db8500_altcx_pins[]`, `db8500_prcm_gpiocr_regs[]`, and `nmk_db8500_soc`. `nmk_pinctrl_db8500_init()` just returns that static descriptor block to the common driver.
- Pin numbering is sparse and intentionally includes “Hole” gaps. That matters because later code treats pins as global GPIO offsets, while the pin descriptor list only exposes routed/usable pins.
- Group naming encodes peripheral, alt column, and slice number, e.g. `u0_a_1`, `i2c2_b_2`. The file models a large mux surface: UART/MSP/I2C/MMC/LCD/keypad/modem/HSI/USB plus multiple “Other Cx” modes that need extra PRCM GPIOCR bits beyond plain ALT C.
- Dependencies are the Nomadik GPIO/pinctrl types and macros from `<linux/gpio/gpio-nomadik.h>` and the generic pinctrl descriptors from `<linux/pinctrl/pinctrl.h>`. The PRCM Alternate-Cx table is consumed by common logic in `pinctrl-nomadik.c`.
- Visible risks: this table is hand-maintained and already shows name drift. `msp0` function groups reference `"msp0rfstck_a_1"` while the declared group is `msp0rfsrck_a_1`, and `uartmod` references `"uartmod_tx_c_1"` while the declared group name pattern is `uartmodtx_c_1`. Those string mismatches can make valid groups unreachable from DT/function selection. The PRCM comments also include unresolved uncertainty (`"STMAPE or U2_RXD ???"`), which is a study target.

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik-stn8815.c`
- STN8815 SoC data file for the same Nomadik core, but much smaller than DB8500. It declares the chip’s usable pins, a limited group set, function mappings, and exports them through `nmk_stn8815_soc`.
- Core data structures are `nmk_stn8815_pins[]`, `nmk_stn8815_groups[]`, `nmk_stn8815_functions[]`, and `nmk_pinctrl_stn8815_init()`. There is no PRCM Alternate-Cx table here.
- The modeled functions are narrow and board-facing: `u0`, `u1`, `mmcsd`, `i2c0`, `i2c1`, `i2cusb`, `clcd`, and `usb`. The file also explicitly records that GPIOs `124-127` are not routed to package pins.
- Integration role is straightforward: the common `pinctrl-nomadik.c` probe chooses this SoC block for compatible `"stericsson,stn8815-pinctrl"`, then all mux/group queries are served from these arrays.
- Dependencies are the same Nomadik pinctrl/GPIO macros as the DB8500 file, but this SoC only relies on basic ALT A/B/C muxing.
- Risks and study notes: naming/comments are less systematic than DB8500 (`mmcsd_b_1_pins` is declared in the “Altfunction A” region, and `usbhs_c_1_pins` sits under the B section), which is harmless to the compiler but makes audit harder. As with DB8500, all mux coverage is static manual data, so drift versus datasheet or DT bindings is the main maintenance risk.

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik.c`
- Common Nomadik pinctrl/pinmux/pinconf driver. It bridges Linux pinctrl APIs to Nomadik GPIO hardware, and relies on SoC-specific tables from the DB8500/STN8815 files plus GPIO chip state populated by `gpio-nomadik`.
- The big conceptual piece is the packed 32-bit pin configuration format defined by `PIN_*` macros. It encodes pin number, alt function, pulls, direction/value, sleep-mode behavior, GPIO-mode override, and low-EMI state. DT properties like `ste,input`, `ste,output`, `ste,sleep-*`, `ste,gpio` are translated into these bitfields.
- Key runtime structures/functions are `struct nmk_pinctrl`, global `nmk_gpio_chips[]`, `nmk_pmx_set()` for mux changes, `nmk_pin_config_set()` for electrical config, `nmk_pinctrl_dt_node_to_map()` for DT translation, and `nmk_pinctrl_probe()` for SoC selection and GPIO/PRCM discovery.
- A distinctive integration detail is Alternate-C handling. `nmk_pmx_set()` treats ALT C specially, using `nmk_gpio_glitch_slpm_init()/restore()` and `__nmk_gpio_set_mode_safe()` to avoid glitches when both AFSLA/AFSLB bits change. For DB8500 it also calls `nmk_prcm_altcx_set_mode()` to toggle extra PRCM GPIOCR bits for ALT C1..C4.
- Dependencies are broad: pinctrl core, pinmux/pinconf helpers, OF/fwnode parsing, clocks, IRQ infrastructure, and Nomadik GPIO helper functions such as `nmk_gpio_populate_chip()`, `__nmk_gpio_make_output()`, `__nmk_gpio_set_slpm()`, and debug helpers defined elsewhere.
- Visible risks: `nmk_dt_pin_config()` always returns `0`, even when a DT choice index is out of range, so bad DT values can be silently ignored/merged. `nmk_find_pin_name()` can return `NULL`, but config-map creation does not validate that before storing `group_or_pin`. `pin_config_get` is unimplemented, so readback support is intentionally absent. This file also assumes the SoC tables are internally consistent; string typos in those tables will only surface indirectly at mux time.

## `sources/bpf-next/drivers/pinctrl/nuvoton/Kconfig`
- Kconfig for Nuvoton pinctrl families. It exposes `PINCTRL_WPCM450`, `PINCTRL_NPCM7XX`, `PINCTRL_NPCM8XX`, and `PINCTRL_MA35D1`, with `PINCTRL_MA35` as a hidden common dependency bucket.
- The symbols pull in the expected kernel subsystems: `PINMUX`, `PINCONF`, generic pinctrl helpers, GPIO support, IRQ-chip integration, and for some families `MFD_SYSCON`.
- `PINCTRL_MA35` is intentionally not user-visible and is selected by `PINCTRL_MA35D1`; that split matches the code layout where `pinctrl-ma35.c` is common logic and `pinctrl-ma35d1.c` is the SoC frontend.
- Integration role is purely build-time. The Makefile uses these symbols to decide which objects are compiled into the kernel or modules.
- Study note: there is a policy difference across families. `WPCM450` and `NPCM8XX` are `tristate`, `NPCM7XX` and `MA35D1` are built-in `bool`, so module support is intentionally uneven.
- Risk surface here is low; the main thing to verify in follow-up is that each `select` set matches what the corresponding driver actually uses.

## `sources/bpf-next/drivers/pinctrl/nuvoton/Makefile`
- Build glue for Nuvoton pinctrl drivers. Each config symbol maps directly to one object: `pinctrl-wpcm450.o`, `pinctrl-npcm7xx.o`, `pinctrl-npcm8xx.o`, `pinctrl-ma35.o`, and `pinctrl-ma35d1.o`.
- The MA35 split is important: `CONFIG_PINCTRL_MA35` builds the common core, while `CONFIG_PINCTRL_MA35D1` builds the SoC-specific frontend. Kconfig ensures the shared object is selected when the MA35D1 driver is enabled.
- Integration role is standard kbuild composition; there is no generated code or conditional subdir logic here.
- Risk is mainly configuration coupling: if Kconfig selection changed, it would be easy to build only the common MA35 object or only the frontend incorrectly. In the current file, that dependency is delegated to Kconfig rather than enforced here.

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35.c`
- Shared MA35 pinctrl/GPIO/IRQ implementation. It provides Linux pinctrl ops, mux programming through a syscon regmap, per-bank GPIO chips, GPIO IRQ demuxing, generic pinconf support, and DT parsing for Nuvoton MA35-family SoCs.
- Important data structures are `struct ma35_pin_setting` (one pin’s mux register info plus configs), `struct ma35_pin_bank` (one GPIO bank’s MMIO/clock/IRQ/gpiochip state), `struct ma35_pin_ctrl`, and `struct ma35_pinctrl`. Important APIs are `ma35_pinctrl_probe()`, `ma35_pinctrl_probe_dt()`, `ma35_pinmux_set_mux()`, `ma35_gpiolib_register()`, and the `ma35_pinconf_*` helpers.
- DT integration is dynamic rather than hard-coded. Function nodes are read from the pinctrl device tree, each group node carries `nuvoton,pins` triples, and `pinconf_generic_parse_dt_config()` supplies per-pin generic configs. `get_pin_num()` from the SoC info translates mux register coordinates back to global pin numbers.
- GPIO and IRQ integration is substantial. `ma35_gpio_core_to_request()` forces a requested GPIO back to mux value 0 in the MFP syscon, direction/data helpers operate on bank-local MMIO, and `ma35_gpio_irqchip` exposes per-pin interrupts using a chained parent IRQ per bank.
- Dependencies include `syscon`/`regmap`, generic pinconf parsing, gpiolib IRQ-chip helpers, clock APIs, OF/fwnode iteration, and the SoC descriptor contract from `pinctrl-ma35.h`.
- Visible risks: `ma35_pinconf_set_output()` ignores its `out` argument and always programs output mode. `ma35_irq_irqtype()` treats level and edge types the same and always installs `handle_edge_irq`, so level-trigger semantics look wrong. `ma35_pinctrl_parse_functions()` uses a `static` `grp_index`, which is unsafe across multiple probes/instances. `ma35_pinctrl_get_soc_data()` increments bank index without checking `MA35_GPIO_BANK_MAX`. Many register read-modify-write paths are unlocked, so concurrent pinconf/GPIO activity could race.

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35.h`
- Shared header for MA35-family pinctrl drivers. It defines the SoC description contract consumed by `pinctrl-ma35.c` and the macros used by SoC frontend files to declare pin tables.
- Important types are `struct ma35_mux_desc`, `struct ma35_pin_data`, and `struct ma35_pinctrl_soc_info`. The critical callback is `get_pin_num(offset, shift)`, which lets the common DT parser convert mux-register coordinates into global pin numbers.
- `MA35_PIN()` is the main declaration macro. It builds a `pinctrl_pin_desc` with a `drv_data` payload containing the mux register offset/shift and an inline mux-name table created from `MA35_MUX()` entries.
- Integration role: SoC files like `pinctrl-ma35d1.c` use these macros to emit the static pin catalog, then hand a filled `ma35_pinctrl_soc_info` to `ma35_pinctrl_probe()`.
- Study note: in the visible common driver, the per-pin `muxes` metadata stored in `drv_data` is not consulted during DT parsing or mux programming. That means the pin table is partly declarative documentation, and DT `nuvoton,pins` values are not validated against the named mux list.
- Risk: because mux names/mux values exist both in the SoC pin table and in DT, drift can occur silently unless another validation path exists outside the shown code.

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35d1.c`
- MA35D1 SoC frontend. It supplies the enormous static `ma35d1_pins[]` table, a register-coordinate-to-pin-number mapping function, the SoC info struct, OF match table, PM wrappers, and a thin probe that delegates to the common `ma35_pinctrl_probe()`.
- The main payload is the `MA35_PIN(...)` table. Each entry binds a Linux pin number to a pin name, MFP register offset/shift, and a list of named mux alternatives such as UART/I2C/SPI/EBI/CAN/LCM/CCAP/RGMII.
- `ma35d1_get_pin_num()` is central to DT integration: `return (offset - 0x80) * 2 + shift / 4;`. Given the common parser’s bank/port-to-offset rules, this is how DT `nuvoton,pins` entries are mapped back to global pin indices.
- Integration role is otherwise minimal: the driver registers on compatible `"nuvoton,ma35d1-pinctrl"` via `arch_initcall()`, then reuses the shared MA35 implementation for all runtime behavior.
- Visible risks: the pin table appears internally inconsistent near the `PN` block. After `PN0..PN7` at pins `202..209`, the file declares `PN10..PN15` at `210..215`, then declares `PN8..PN15` again at `216..223`. That duplicates names and register coordinates, and it conflicts with `ma35d1_get_pin_num()` which maps offset `0xec`/shift `0x8` to pin `218`, not `210`. Those earlier `PN10..PN15` entries look unreachable or misnumbered.
- Study note: this file duplicates a large amount of mux truth in source. Since the common driver programs muxes from DT triples rather than from the per-pin mux list, the static table is best treated as an auditable hardware catalog, not as the sole source of enforcement.
