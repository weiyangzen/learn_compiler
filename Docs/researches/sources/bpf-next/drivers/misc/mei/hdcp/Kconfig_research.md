# Research: sources/bpf-next/drivers/misc/mei/hdcp/Kconfig

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hdcp/Kconfig`
Purpose: Kconfig entry for the optional MEI HDCP 2.2 client driver.

Important symbols/configuration:
- `config INTEL_MEI_HDCP` is `tristate`.
- Depends on `INTEL_MEI_ME`.
- Also requires at least one of `DRM_I915`, `DRM_XE`, or `COMPILE_TEST`.

Dependencies:
- Ties this driver to Intel display stacks and the MEI ME transport.

Integration role:
- Build-time gate for exposing HDCP-over-MEI support.

Risks:
- Dependency expression allows build coverage with `COMPILE_TEST`, so runtime availability still depends on matching firmware/device stack.

Study notes:
- The help text explicitly frames this as a service bridge for Intel display drivers, not a standalone HDCP implementation.
