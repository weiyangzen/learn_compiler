# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci_test.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci_test.h`
- Purpose: shared fake-device test types and generator declarations.
- Important symbols: `struct xe_pci_fake_data` and all `xe_pci_*_gen_param` / `xe_pci_fake_device_init` prototypes.
- Dependencies: platform/SR-IOV/step enums and KUnit.
- Integration role: common interface between the fake PCI helper implementation and test suites.
- Risks: public test API surface; changes ripple into many tests.
- Study notes: `xe_pci_fake_data` is the minimal knob set for shaping a synthetic `xe_device`.
