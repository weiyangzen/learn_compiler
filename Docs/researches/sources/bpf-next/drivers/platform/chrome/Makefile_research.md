# Research: sources/bpf-next/drivers/platform/chrome/Makefile

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/Makefile`
ChromeOS platform Kbuild mapping: it composes EC transport objects (`cros_ec_i2c.o`, `cros_ec_lpcs.o`, `cros_ec_ishtp.o`, etc.), feature drivers, and multi-object bundles like `cros-ec-typec.o` and `cros-ec-proto.o`. It also injects include paths for trace-related objects. Study note: `CONFIG_CROS_EC_TYPEC_ALTMODES` conditionally extends the type-C object list, so feature granularity exists even within one module.
