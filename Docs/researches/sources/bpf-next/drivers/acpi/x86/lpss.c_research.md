# Research: sources/bpf-next/drivers/acpi/x86/lpss.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/x86/lpss.c`
Purpose: ACPI enumeration, clock setup, power-management domain, and device-link glue for Intel LPSS devices across Lynxpoint/BayTrail/Braswell/Broadwell generations.

Important symbols/configuration: `struct lpss_device_desc` encodes per-HID behavior: flags, private-register offset/size, extra properties, setup hook, and resume phase. The large `acpi_lpss_device_ids[]` maps ACPI HIDs to those descriptors. Key setup hooks are `lpss_uart_setup()`, `byt_i2c_setup()`, PWM lookup installers, and reset deassertion. `register_device_clock()` builds clock trees from LPSS private registers. `lpss_device_links[]` adds selective supplier/consumer `device_link`s based on `_DEP` and DMI exceptions. PM is handled through `acpi_lpss_pm_domain`, with save/restore of private registers and special IOSF/PMC choreography under `LPSS_QUIRK_ALWAYS_POWER_ON`.

Dependencies: ACPI scan handlers, platform device creation, MMIO mapping, Intel LPSS clock provider, PM runtime/system PM, x86 CPU matching, PMC Atom and IOSF MBI, sysfs, PWM, and property APIs. Large parts are gated by `CONFIG_X86_INTEL_LPSS`; a stub handler exists otherwise.

Integration role: This is the main bridge from ACPI-enumerated LPSS hardware to Linux platform devices and correct PM semantics. It also exposes latency tolerance control through sysfs and `dev->power.set_latency_tolerance`.

Risks: Very stateful. `acpi_lpss_create_device()` skips devices with missing MMIO by zeroing `platform_id`, intentionally changing later enumeration behavior. Clock registration allocates derived clock names and depends on correct private-register layout. PM ordering is delicate, especially `resume_from_noirq` devices and the PMC/IOSF LPSS-island power quirk. Incorrect `prv_size_override` or MMIO sizing breaks LTR/sysfs access.

Study notes: The file is descriptor-driven; most platform-specific behavior is data, not branching. The fallback non-`CONFIG_X86_INTEL_LPSS` build still registers ID coverage so ACPI core recognizes the namespace objects even without full LPSS support.
