# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_i2c.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_i2c.c`
- Purpose: probes/registers the Xe MMIO-backed DesignWare I2C host adapter and the attached management-controller client device(s).
- Key symbols: `xe_i2c_read_endpoint()` reads the endpoint descriptor from MMIO; `xe_i2c_register_adapter()` creates a `platform_device` with software-node properties; `xe_i2c_notifier()` watches `i2c_bus_type` for the adapter to appear; `xe_i2c_irq_handler/reset/postinstall()` bridge Xe interrupts into the I2C adapter IRQ.
- Dependencies/configuration: depends on PCI, platform bus, software fwnodes, regmap callbacks over Xe MMIO, optional endpoint IRQ capability bit `XE_I2C_EP_CAP_IRQ`, survivability-mode gating, and SR-IOV PF-only availability.
- Integration role: `xe_i2c_probe()` is the entry point from the Xe device; it powers up the hidden controller, registers bus notifier + adapter + optional IRQ domain, then asynchronously creates the `"amc"` I2C client once the adapter device exists.
- Risks/study notes: client creation is async and ordered via notifier/workqueue rather than direct probe; only `client[0]` is instantiated even though the endpoint format supports up to 3 addresses; interrupt forwarding relies on deassert/reassert of config bits; suspend/resume paths directly poke PCI config shadow registers in MMIO.
