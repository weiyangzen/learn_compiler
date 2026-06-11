# Research: sources/bpf-next/include/linux/pinctrl/pinconf.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/pinctrl/pinconf.h`
Declares the `struct pinconf_ops` vtable that pin configuration-capable pinctrl drivers implement. Important hooks are per-pin/group get/set plus optional debugfs renderers; `is_generic` is compiled only with `CONFIG_GENERIC_PINCONF`. This is purely an interface header, so study should focus on return-code conventions (`-ENOTSUPP` vs `-EINVAL`) because they define how the core distinguishes unsupported configs from disabled ones.
