# Research: sources/bpf-next/drivers/input/keyboard/cypress-sf.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/cypress-sf.c`
- Purpose: I2C touchkey driver for Cypress StreetFighter hardware, exposing a small bitmask of capacitive buttons as Linux keys.
- Important symbols/config: `struct cypress_sf_data`; status register `CYPRESS_SF_REG_BUTTON_STATUS`; supplies `vdd`/`avdd`; optional `linux,keycodes` property with fallback to Back/Menu.
- Dependencies/integration: uses SMBus byte reads, bulk regulator APIs, threaded IRQs, PM suspend/resume hooks, and input core registration.
- Risks: status width is effectively limited to one byte, so key count beyond 8 would not make sense; resume does not refresh current key state before reenabling IRQs; probe defaults to two keys if the property length query fails.
- Study notes: change detection is bitmap-based against cached `keystates`; regulators are lifecycle-managed with a devm action so normal teardown always powers the device down.
