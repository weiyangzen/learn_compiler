# Research: sources/bpf-next/include/linux/iio/driver.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/driver.h`
- Purpose: provider-side API for registering in-kernel IIO consumer mappings.
- Important symbols: `iio_map_array_register()`, `iio_map_array_unregister()`, `devm_iio_map_array_register()`.
- Dependencies/integration: connects provider `iio_dev` instances to consumer names via `struct iio_map`.
- Risks: mapping registration is global enough that bad names can bind the wrong consumer/provider pair.
- Study notes: this is the inverse of `consumer.h`: providers publish channel aliases here so kernel consumers can discover them.
