# Research: sources/bpf-next/drivers/mfd/bcm2835-pm.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/bcm2835-pm.c`
- Purpose: MFD wrapper around the Broadcom BCM2835-family PM block, primarily exposing watchdog and optionally power-domain functionality.
- Important symbols: `bcm2835_pm_get_pdata()`, child cell arrays `bcm2835_pm_devs` and `bcm2835_power_devs`, SoC match data enum usage.
- Dependencies/config: platform resources with either named `reg-names` or old positional layout; optional ASB and RPiVid ASB mappings influence whether power child is registered.
- Integration role: probe maps PM and optional ASB regions, stores SoC type, always adds the watchdog child, and adds the power child if hardware/resources indicate full PM register visibility.
- Risks: compatibility with old DTBs relies on positional resource ordering; partial ASB mapping failures are silently downgraded to “no power child”.
- Study notes: this is a resource-discovery shim more than a functional PM core.
