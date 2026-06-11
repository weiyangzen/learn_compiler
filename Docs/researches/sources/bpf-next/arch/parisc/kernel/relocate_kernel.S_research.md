# Research: sources/bpf-next/arch/parisc/kernel/relocate_kernel.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/relocate_kernel.S`
- Purpose/integration: `kexec` relocation stub that disables translation, runs from a physical location, walks the `kimage->head` indirection/source/destination list, copies pages, and jumps into the new kernel with handoff parameters.
- Key symbols/deps/risks/study notes: `relocate_new_kernel`, `relocate_new_kernel_size`, and the `kexec_*` parameter slots/offset symbols are ABI-facing pieces used by the kexec loader. The code is tightly coupled to the generic kexec entry encoding bits (`IND_*`) and to PA-RISC RFI/PSW behavior; risk is mostly in the no-safety-net nature of physical-mode copying and the fact that any offset/layout drift breaks boot.
