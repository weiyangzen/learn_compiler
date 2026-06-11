## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-owl.c`
Purpose: common Actions OWL pinctrl/gpio/IRQ implementation shared by SoC-specific tables. It registers Linux `pinctrl`, `pinmux`, `pinconf`, and `gpio_chip` interfaces, then maps SoC metadata from `struct owl_pinctrl_soc_data` into register updates.

Important symbols/configuration: `struct owl_pinctrl` is the runtime state holder. `owl_update_bits()`, `owl_read_field()`, and `owl_write_field()` are the register-field helpers. `owl_pinctrl_ops`, `owl_pinmux_ops`, and `owl_pinconf_ops` expose generic pinctrl behavior. `owl_set_mux()` computes shared MFP field values via `get_group_mfp_mask_val()`. GPIO and IRQ support centers on `owl_gpio_get_port()`, the `owl_gpio_*` methods, `irq_set_type()`, `owl_gpio_irqchip`, `owl_gpio_irq_handler()`, and `owl_gpio_init()`. `owl_pinctrl_probe()` wires clocks, MMIO, pinctrl registration, IRQ discovery, and GPIO registration.

Dependencies: Linux pinctrl core, generic pinconf helpers, gpiochip/irqchip APIs, platform/OF resource APIs, and SoC callbacks `padctl_arg2val` / `padctl_val2arg`. All SoC-specific register layouts, pads, groups, functions, and ports come from the header-defined data structures.

Integration role: this file is the reusable engine for `pinctrl-s500.c`, `pinctrl-s700.c`, and `pinctrl-s900.c`. Those files only need to supply static descriptors and a probe wrapper.

Risks: many mux groups share the same register field, so correctness depends entirely on SoC tables matching hardware. `get_group_mfp_mask_val()` wraps function indices larger than field width (`id -= option_num`), which is subtle and table-sensitive. IRQ both-edge support is software-emulated by flipping edge polarity in `owl_gpio_irq_ack()`, so missed edges are possible under fast toggling. `owl_pinctrl_desc` is a writable global reused in probe, which is simple but not per-instance.

Study notes: read this file first to understand the contract that SoC tables must satisfy: groups expose either mux, drive-strength, or slew-rate fields; per-pad pinconf only supports pull/schmitt via table lookups; GPIO numbering is flattened across ports and then remapped back by `owl_gpio_get_port()`.

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-owl.h`
Purpose: shared ABI-like definition layer for OWL pinctrl drivers. It defines the table formats, register-field constants, and helper macros used by SoC-specific source files.

Important symbols/configuration: macros `MUX_PG`, `DRV_PG`, `SR_PG`, `FUNCTION`, `PAD_PULLCTL_CONF`, `PAD_ST_CONF`, `PAD_INFO*`, and `OWL_GPIO_PORT` generate dense static initializers. Core data structures are `struct owl_pingroup`, `struct owl_padinfo`, `struct owl_pinmux_func`, `struct owl_gpio_port`, and `struct owl_pinctrl_soc_data`. It also defines drive-strength enum values and GPIO interrupt encoding constants like `OWL_GPIO_INT_EDGE_RISING`.

Dependencies: depends on register-offset macros being defined by each SoC file before macro expansion. The probe prototype `owl_pinctrl_probe()` is the main entry point consumed by SoC drivers.

Integration role: this header is the schema that binds SoC description files to the generic implementation in `pinctrl-owl.c`. The macros hide repetitive boilerplate and make the SoC files largely data declarations.

Risks: these macros assume consistent naming conventions (`group_name##_pads`, `fname##_groups`, `PAD_PULLCTL##reg`, etc.), so typos silently become compile-time or initialization problems. `struct owl_pingroup` mixes mux, drive, and slew metadata in one type, so unused fields are populated with `-1`; the generic code must respect those sentinels.

Study notes: understanding `owl_pingroup` is critical. A “group” in these drivers may represent a mux selector, a drive-strength selector, or a slew-rate selector depending on which fields are valid.

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-s500.c`
Purpose: S500 SoC specialization for the OWL core. It enumerates pads, mux functions, mux groups, drive-strength groups, pad pull/schmitt capabilities, GPIO port layout, and pinconf value translation.

Important symbols/configuration: register offsets `MFCTL*`, `PAD_PULLCTL*`, `PAD_ST*`, `PAD_DRV*` define the local register map. `s500_pads[]` is the full pin namespace. `enum s500_pinmux_functions` and `s500_functions[]` define logical functions exported to pinmux. `s500_groups[]` mixes `MUX_PG` and `DRV_PG` entries. `s500_padinfo[]` declares which pads support pull and/or schmitt settings. `s500_gpio_ports[]` maps port MMIO layouts. `s500_pad_pinconf_arg2val()` and `_val2arg()` translate Linux generic pull/schmitt configs to hardware values. `s500_pinctrl_data` is the single SoC descriptor passed to `owl_pinctrl_probe()`.

Dependencies: built on `pinctrl-owl.h` macros and `owl_pinctrl_probe()`. Linux-visible compatible string is `"actions,s500-pinctrl"` via the OF match table.

Integration role: pure data/configuration layer for the generic OWL engine; it defines how S500 hardware registers are interpreted.

Risks: many groups intentionally share identical bitfields (`rmii_txd0_mfp` and `rmii_txd1_mfp`, `ks_in*`, etc.), so group/function ordering must exactly match hardware encoding. Some mux function enum entries are commented out (`I2C2`, `SIRQ*`) while pads still exist, so feature exposure is intentionally incomplete. `PAD_PULLCTL_CONF(DNAND_D0..D7, 2, 2, 1)` maps eight data pins to the same pull field, which is hardware-driven but easy to misread during maintenance.

Study notes: this file is a good baseline because it is table-heavy but comparatively regular: no slew-rate groups, no dummy function-group strings, and simple pull encoding (`down`/`up` only).

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-s700.c`
Purpose: S700 SoC specialization for the OWL core, extending the same pattern as S500 with a larger Ethernet/I/O matrix and additional mux modes such as Bluetooth.

Important symbols/configuration: `s700_pads[]`, `enum s700_pinmux_functions`, `s700_groups[]`, `s700_functions[]`, `s700_padinfo[]`, `s700_gpio_ports[]`, and `s700_pinctrl_data` are the key data blocks. New function space includes `S700_MUX_BT`, explicit `SIRQ0/1/2`, and `I2C2`. Port E has 8 GPIOs rather than 4. Pinconf translation functions again map generic pull/schmitt settings into small hardware enums.

Dependencies: same OWL core contract as S500. OF match string is `"actions,s700-pinctrl"`.

Integration role: SoC descriptor only; probe delegates directly to `owl_pinctrl_probe()`. Compared with S500, it exercises more of the common code’s flexibility: more GPIOs, more mux alternatives, and broader function-group cross-linking.

Risks: several function group arrays contain names not defined as visible `s700_groups[]` entries in this file, such as `eth_smi_dummy`, `uart2_dummy`, `uart3_dummy`, `i2c1_dummy`, `dsi_dummy`, `nand_dummy`, and odd names like `mfp1_16_14_mfp`; the resolution mechanism is not visible here, so these strings are a review hotspot. Some comments and function names still say `eth_rmii` while enum values use `RGMII/SGMII`, which can obscure hardware intent. As in S500, many groups share bitfields, so order in each `*_mfp_funcs[]` array is semantically significant.

Study notes: compare this file directly against `pinctrl-s500.c` to see how the same macro framework scales. The main things to track are changed GPIO numbering, extra mux functions, and the appearance of string-only “dummy” group references.

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-s900.c`
Purpose: S900 SoC specialization for the OWL core with the richest feature set in this subset: more GPIO ports, two NAND banks, two CSI blocks, extra I2C/UART variants, and both drive-strength and slew-rate group support.

Important symbols/configuration: besides `MFCTL*`, `PAD_PULLCTL*`, `PAD_ST*`, and `PAD_DRV*`, this file adds `PAD_SR0..2` and uses `SR_PG(...)` entries in `s900_groups[]`. `enum s900_pinmux_functions` is much broader, including `ERAM`, `GPU`, `USB20`, `USB30`, `MIPI_CSI0/1`, `MIPI_DSI`, `NAND0/1`, and auxiliary SIRQ selectors. `s900_padinfo[]` is more expressive because pull encoding supports `HIZ`, `DOWN`, `UP`, and `HOLD`. `s900_gpio_ports[]` defines six ports with irregular widths and offsets. `s900_pad_pinconf_arg2val()` / `_val2arg()` are the only visible callbacks here that support all four generic bias modes plus schmitt.

Dependencies: same OWL core. OF compatible is `"actions,s900-pinctrl"`.

Integration role: this is the most complete exercise of the generic core: mux groups, drive-strength groups, slew-rate groups, richer pull semantics, and a more irregular GPIO layout.

Risks: string group lists again include names not defined in visible `s900_groups[]`, e.g. `eth_smi_dummy`, `uart2_dummy`, `uart3_dummy`, `i2s0_dummy`, `pcm1_dummy`, `mipi_dsi_dummy`, `nand0_dummy`, `nand1_dummy`, plus a few probable typos like `"uart0_tx_mfp_pads"` and `"uart4_rx_tx_mfp_pads"` where group names elsewhere are without `_pads`. Because `s900_groups[]` interleaves mux, drive, and slew groups in one array, downstream pinconf calls depend on selecting the correct group type. Port definitions are nonuniform (`B`/`C`/`D`/`E` interrupt offsets differ substantially), so GPIO/IRQ bugs would be table-driven, not algorithmic.

Study notes: this file shows the full expressive envelope of the OWL framework. If studying the design, start from `s900_pinctrl_data`, then inspect how pull encodings differ from S500/S700, then inspect how `SR_PG` extends group-based pin configuration.

## `sources/bpf-next/drivers/pinctrl/aspeed/Kconfig`
Purpose: Kconfig menu definitions for Aspeed pinctrl support, separate from the Actions OWL drivers above.

Important symbols/configuration: `PINCTRL_ASPEED` is the hidden base symbol enabling shared objects and selecting `MFD_SYSCON`, `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `REGMAP_MMIO`. `PINCTRL_ASPEED_G4`, `G5`, and `G6` are user-visible booleans gated by machine-specific symbols or `COMPILE_TEST`, all requiring `OF`.

Dependencies: architecture symbols `ARCH_ASPEED` / `MACH_ASPEED_G*`, device tree support, and the Linux pinctrl/regmap stack.

Integration role: controls whether the Aspeed pinctrl objects in the adjacent `Makefile` are built.

Risks: `PINCTRL_ASPEED` is `bool` without prompt, so it is only reachable through the SoC-specific options. GPIO support is explicitly separate, so enabling pinctrl alone does not provide GPIO.

Study notes: this file is straightforward build plumbing; the interesting detail is the layered symbol structure where SoC options select a common hidden base.

## `sources/bpf-next/drivers/pinctrl/aspeed/Makefile`
Purpose: build rules for the Aspeed pinctrl directory.

Important symbols/configuration: `ccflags-y += -Woverride-init` enables warnings relevant to designated initializers. `obj-$(CONFIG_PINCTRL_ASPEED)` builds common `pinctrl-aspeed.o` and `pinmux-aspeed.o`; `obj-$(CONFIG_PINCTRL_ASPEED_G4/G5/G6)` add SoC-specific objects.

Dependencies: directly mirrors the Kconfig symbols from the companion `Kconfig`.

Integration role: composes the common Aspeed core with per-generation implementations at link time.

Risks: `-Woverride-init` suggests the codebase intentionally uses or guards against repeated designated initializers; that is worth remembering when reading the Aspeed source itself. Otherwise this is minimal and conventional.

Study notes: the split here matches the OWL pattern conceptually: common core objects plus SoC-specific objects, but expressed through Makefile linkage instead of a single data-driven source file.
