# Research: sources/binutils-gdb/config/gcc-plugin.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/gcc-plugin.m4`
Purpose: detect whether the host can support GCC plugins and locate LTO plugin options for host/target.

Important symbols/configuration: `GCC_ENABLE_PLUGINS`, `GCC_PLUGIN_OPTION`, `GCC_PLUGIN_OPTION_FOR_TARGET`; manipulates `enable_plugin`, `pluginlibs`, tests exported symbols, `-rdynamic`, `-ldl`, `-fPIC -shared`, and scans for `liblto_plugin.*`. Dependencies: host linker/object dump/nm behavior, `dlopen`, PIC/shared support, `ar`, target compiler variables. Integration role: central plugin-capability gate for GCC/plugin-enabled binutils flows. Risks/study notes: MinGW is opt-in and special-cased; Darwin uses different export-symbol check; plugin support is disabled if any required host property is missing.
