# Research: sources/bpftool/src/gen.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/gen.c`
- Purpose: implements `bpftool gen` for three distinct codegen/tooling paths: ELF linking (`object`), skeleton/subskeleton header generation from BPF ELF+BTF, and minimized CO-RE target BTF generation (`min_core_btf`).
- Important symbols/config: `get_map_ident()`, `get_datasec_ident()`, and the BTF-walking helpers shape generated C identifiers; `use_loader` flips between classic `bpf_object_skeleton` output and loader-program output; the `btfgen_*` family marks only relocation-relevant BTF types/members and then reconstructs a reduced BTF file.
- Dependencies/integration: depends on deep libbpf internals (`bpf_object__gen_loader`, `bpf_load_and_run`, `skip_mods_and_typedefs`, `bpf_core_calc_relo_insn`, linker APIs), BTF dump APIs for type emission, and globals from `main.c` such as `sign_progs`, `verifier_logs`, and key/cert paths.
- Risks/study notes: codegen is string-template-heavy and brittle by construction; one visible bug is `printf("t\tint %s_fd;\n", ident);` in the loader+struct_ops link generation path, which would emit malformed code; generated memory layout for datasecs intentionally assumes max 32-bit alignment to stay conservative across targets; loader mode actually loads the object during generation, so generation is not a pure offline transform.
