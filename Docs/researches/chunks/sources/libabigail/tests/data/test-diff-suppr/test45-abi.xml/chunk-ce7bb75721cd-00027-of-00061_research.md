## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial `libabigail` ABI XML corpus, not executable code. It records exported ABI declarations for Linux-kernel-like subsystems under `<abi-instr>` blocks, including source paths, language (`LANG_C89`), 64-bit address size, type IDs, layout offsets, function prototypes, ELF symbol IDs, and selected global variables.

Important visible ABI areas:

- Pinctrl: `dev_pin_info`, `function_desc`, map helpers such as `pinctrl_utils_reserve_map`, `pinctrl_utils_add_map_mux`, `pinctrl_utils_add_map_configs`, `pinctrl_utils_free_map`, generic pinmux helpers, device-tree parsing, and generic pinconf map conversion/free helpers.
- GPIO: core structs/enums such as `gpio_desc`, `gpio_device`, `gpio_array`, `gpiod_lookup`, `gpiod_lookup_table`, `gpiod_hog`, `gpio_descs`, `gpio_lookup_flags`, `gpiod_flags`, and `of_gpio_flags`; broad exported APIs for chip registration/removal, descriptor lookup, direction/value operations, IRQ integration, device-managed GPIO, legacy GPIO, OF GPIO, and devprop naming.
- PWM: `pwm_device`, `pwm_chip`, `pwm_ops`, `pwm_state`, `pwm_args`, `pwm_capture`, `pwm_polarity`; exported APIs for chip registration, request/free, state application, capture, OF/fwnode/devm lookup, and chip-private data.
- PCI: config-space accessors, bus/resource helpers, probing/scanning, host bridge setup, removal, device power/state management, reset, BAR/resource APIs, driver registration, search helpers, ROM mapping, IRQ helpers, VPD parsing/access, OF helpers, quirks, slots, and a partial MSI section.
- Global variables visible include `pci_root_buses`, `pci_power_names`, `isa_dma_bridge_buggy`, `pci_pci_problems`, `pci_bus_type`, and `pci_slots_kset`.

Dependencies are represented through `type-id-*` references rather than includes. Many referenced types are outside this chunk, so their concrete definitions cannot be inspected here. The XML ties declarations back to kernel header/source paths such as `include/linux/pci.h`, `include/linux/pwm.h`, `include/linux/gpio/consumer.h`, `drivers/gpio/gpiolib.h`, and `drivers/pinctrl/pinmux.h`.

Integration role: this file is test fixture data for ABI comparison/suppression logic. The key contract is structural: symbol names, parameter/return types, enum values, struct sizes, member offsets, and ELF symbol IDs must remain parseable and comparable by libabigail tools.

Risks and study notes:

- The chunk starts and ends mid-document, so XML validity and unresolved `type-id` references cannot be assessed from this view alone.
- Many structs expose exact bit sizes and member offsets; changes here are ABI-significant for the fixture.
- Function prototypes are the primary comparison surface. Renaming symbols, changing parameter order/types, return types, variadic markers, or ELF symbol IDs would affect ABI diff expectations.
- Some flexible/infinite array declarations appear in GPIO and PCI saved-state structures; these are important for ABI modeling and easy to mishandle in parsers.
- PCI host bridge includes bitfield-like members with offsets such as `31`, `30`, etc.; these are worth studying if testing bitfield layout handling.
