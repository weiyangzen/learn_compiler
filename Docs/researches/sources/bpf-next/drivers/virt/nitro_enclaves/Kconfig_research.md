# Research: sources/bpf-next/drivers/virt/nitro_enclaves/Kconfig

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/nitro_enclaves/Kconfig`
- Purpose: config for Amazon Nitro Enclaves support and its KUnit tests.
- Important configuration: `NITRO_ENCLAVES tristate` depends on `(ARM64 || X86) && HOTPLUG_CPU && PCI && SMP`; `NITRO_ENCLAVES_MISC_DEV_TEST` depends on `NITRO_ENCLAVES && KUNIT=y`.
- Integration role: base driver plus optional unit test coverage for misc-device helpers.
- Study notes: CPU hotplug is a hard dependency because CPUs are offlined into the enclave pool.
