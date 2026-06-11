# Research: sources/bpf-next/include/linux/mfd/syscon.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/syscon.h`
Public syscon lookup API for converting DT nodes/phandles/compatibles into shared `regmap`s, with stubs when `CONFIG_MFD_SYSCON` is disabled. This is infrastructure, not a device header: it enables unrelated drivers to share memory-mapped system-control blocks via regmap. Risk is error-handling variation: disabled-config stubs return `ERR_PTR(-ENOTSUPP)` or `NULL` depending on function, so callers must use the right probe pattern.
