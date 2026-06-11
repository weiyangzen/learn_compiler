# Research: sources/bpf-next/arch/x86/platform/iris/iris.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/iris/iris.c`
Standalone module that force-installs an Iris-specific `pm_power_off` callback which toggles a fixed I/O port sequence. Key symbols are `force`, the GIO port constants, `iris_probe()/iris_remove()`, and the tiny platform driver/device pair; dependencies are raw x86 port I/O and legacy `pm_power_off`. Risk is explicit: unless `force=1`, it refuses to arm; with `force=1`, detection is only a single input-port sanity check.
