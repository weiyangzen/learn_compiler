# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_i2c.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_i2c.h`
- Purpose: public API and types for Xe I2C support.
- Key symbols: `struct xe_i2c_endpoint`, `struct xe_i2c`, `XE_I2C_EP_COOKIE_DEVICE`, `XE_I2C_EP_CAP_IRQ`, and probe/IRQ/PM helpers.
- Dependencies/configuration: real API is enabled under `CONFIG_I2C`; otherwise all entry points become inert stubs.
- Integration role: stores adapter/client/notifier/IRQ-domain state under `xe->i2c`.
- Risks/study notes: endpoint format is tiny and firmware-defined, so most logic assumes the MMIO cookie and capability bits are trustworthy.
