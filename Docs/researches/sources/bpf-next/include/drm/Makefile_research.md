# Research: sources/bpf-next/include/drm/Makefile

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/drm/Makefile`
Header self-test build rule for DRM includes. It discovers all `*.h`, generates `*.hdrtest` targets under `CONFIG_DRM_HEADER_TEST`, compiles each header twice to catch missing guards, runs kernel-doc, then touches the output. Integration role is build-time hygiene; risk is mostly tooling-related if headers are not self-contained or kernel-doc clean.
