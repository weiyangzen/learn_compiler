# Research: sources/bpf-next/drivers/pmdomain/bcm/raspberrypi-power.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/bcm/raspberrypi-power.c`
Purpose: firmware-mediated power-domain provider for Raspberry Pi platforms. Important symbols: `rpi_power_domain(_packet)`, `rpi_power_domains`, firmware transition helper `rpi_firmware_set_power`, common init helpers, new-interface detection `rpi_has_new_domain_support`, and `rpi_power_probe`. Dependencies: Raspberry Pi firmware mailbox/property interface, OF power-domain provider APIs, and dt-binding domain IDs. Integration role: discovers whether firmware supports the newer domain interface, initializes many genpds against either the new or legacy tag set, and publishes them as a onecell provider to DT consumers. Risks: all domains are treated as off at boot for Linux refcounting even if firmware keeps them on; only USB intentionally uses the old interface unconditionally; there is no remove path. Study notes: the provider is purely a firmware refcount client, so Linux’s notion of “off” here means “not yet requested by Linux,” not necessarily physically off.
