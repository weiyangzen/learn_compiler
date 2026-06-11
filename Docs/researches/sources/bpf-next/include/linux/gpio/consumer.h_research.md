# Research: sources/bpf-next/include/linux/gpio/consumer.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/gpio/consumer.h`
Purpose: primary modern GPIO consumer API based on opaque descriptors, including lookup, managed/unmanaged lifetime, value I/O, firmware-node acquisition, ACPI mappings, sysfs export, and optional HTE timestamp support. Key symbols/configuration: `struct gpio_descs`, `enum gpiod_flags`, `gpiod_get*`/`devm_gpiod_get*`, raw vs logical value APIs, sleepable vs non-sleepable variants, fwnode/ACPI helpers, `CONFIG_GPIOLIB` feature stubs, and secondary `CONFIG_HTE`, `CONFIG_ACPI`, `CONFIG_GPIO_SYSFS` branches. Dependencies/integration: central interface between drivers and gpiolib, device core, firmware node/property layers, ACPI tables, and optional hardware timestamping. Risks/study notes: API surface is large; key study axes are descriptor lifetime, logical-vs-raw semantics, sleepability constraints, and the difference between optional getters returning `NULL` versus hard failures returning `ERR_PTR`.
