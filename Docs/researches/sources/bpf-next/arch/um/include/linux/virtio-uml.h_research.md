# Research: sources/bpf-next/arch/um/include/linux/virtio-uml.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/linux/virtio-uml.h`
- Purpose: public hook for toggling virtqueue suspend behavior on UML virtio devices.
- Important symbols: `virtio_uml_set_no_vq_suspend()`.
- Dependencies/integration: implemented in `virtio_uml.c`, used by `virtio_pcidev.c`.
- Risks/study notes: this is a narrow contract but affects suspend/resume correctness.
