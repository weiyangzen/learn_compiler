## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is a mid-file slice of an XML ABI corpus used as libabigail test input, not executable code. It serializes the “new” side of a large kernel ABI snapshot for `test-diff-suppr/test46-PR25128`, so its purpose is to give `abidiff`/suppression logic a stable, machine-readable set of exported types, enums, function signatures, and symbol names to compare.

Visible structure is dominated by repeated `<abi-instr>` blocks keyed by source path, each containing `class-decl`, `enum-decl`, `pointer-type-def`, `function-type`, and `function-decl` records. The slice heavily covers Android common-kernel pinctrl/gpio/pwm/pci subsystems:
- Pinctrl/pinconf: `pin_config_param`, `pinconf_generic_params`, `pin_config_item`, `pinctrl`, `pinctrl_state`, `pinctrl_gpio_range`, `group_desc`, plus APIs like `pinctrl_register`, `pinctrl_get`, `pinctrl_select_state`, `pinctrl_add_gpio_range`, `pinmux_generic_add_function`, `pinconf_generic_dt_node_to_map`.
- GPIO: large ABI surface around `gpio_chip`, `gpio_irq_chip`, `gpio_desc`, `gpio_array`, lookup/hog tables, plus consumer/provider APIs such as `gpiod_get*`, `gpiod_set*`, `gpiochip_add_data_with_key`, `gpiochip_irqchip_add_key`, `of_get_named_gpio_flags`, and `devm_*` wrappers.
- PWM: `pwm_device`, `pwm_chip`, `pwm_ops`, `pwm_state`, `pwm_args`, `pwm_capture`, with exported entry points like `pwmchip_add`, `pwm_request`, `pwm_apply_state`, `pwm_get`, `devm_pwm_get`.
- PCI: config-space access helpers in `drivers/pci/access.c`, resource/bus helpers in `drivers/pci/bus.c`, and probe/host-bridge types and functions in `drivers/pci/probe.c` such as `pci_alloc_host_bridge`, `pci_scan_bridge`, `pci_bus_read_config_*`, `pci_user_*`, and `pcie_capability_*`.

Dependencies are expressed indirectly through type IDs and cross-references rather than includes. The file ties exported symbols back to original kernel headers and C files via `filepath`, `line`, `column`, `elf-symbol-id`, and `path` attributes. Function-pointer-rich structs like `gpio_chip`, `gpio_irq_chip`, `pwm_ops`, `pci_host_bridge`, and `hotplug_slot_ops` are ABI-sensitive because field order, offsets, pointee types, and callback signatures are all encoded here.

Integration role in the repository is as golden ABI fixture data for tests around diff suppression. Any libabigail logic that matches by symbol name, path, type graph, struct layout, or enum contents will exercise against this corpus. Because the XML spans multiple kernel subsystems in one file, it is useful for regression coverage of large, realistic ABI graphs instead of toy examples.

Risks and study notes:
- This is a partial view: it starts mid-XML element and ends mid-function list, so conclusions must stay local to visible declarations.
- The file is extremely layout-sensitive. Seemingly minor edits to offsets, type IDs, or symbol names can invalidate expected test outcomes.
- Many type relationships are only readable by chasing `type-id-*` indirections; for manual study, follow each `abi-instr` block as a local namespace and map exported `function-decl` entries back to the nearby struct/enum definitions they use.
- The dense GPIO and PCI surfaces make this chunk especially relevant for suppression bugs involving duplicated symbol patterns, callback typedefs, and large transitive type graphs.
