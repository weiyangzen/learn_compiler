# Research: sources/bpf-next/include/linux/mfd/ocelot.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/ocelot.h`
Purpose: helper functions for obtaining a `regmap` from platform resources in either standalone MMIO mode or MFD-child mode.

Important symbols/configuration: `ocelot_regmap_from_resource_optional()` first tries an `IORESOURCE_MEM` region, maps it with `devm_ioremap_resource()`, and creates an MMIO regmap. If no memory resource exists and the device has a parent, it falls back to `IORESOURCE_REG` and fetches a named regmap from the parent with `dev_get_regmap()`. `ocelot_regmap_from_resource()` wraps the optional form and converts absence into `ERR_PTR(-ENOENT)`.

Dependencies: platform device, resource, regmap, error-pointer, and MMIO resource APIs.

Integration role: this lets child drivers work in both direct-platform and MFD-parented configurations without duplicating resource-acquisition logic.

Risks: the optional helper intentionally suppresses noisy “invalid resource” logging, which is useful for fallback but can hide misdescribed resources if the caller ignores `NULL`. The fallback path depends on the parent already having registered a regmap under the resource name.

Study notes: the distinction between `IORESOURCE_MEM` and `IORESOURCE_REG` is the key design point. This header is about deployment flexibility, not hardware behavior.
