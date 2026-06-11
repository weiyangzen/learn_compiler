# Research: sources/bpf-next/scripts/gcc-plugins/latent_entropy_plugin.c

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gcc-plugins/latent_entropy_plugin.c`
GCC plugin that instruments functions marked `__attribute__((latent_entropy))` and initializes similarly marked globals with pseudo-random compile-time constants. Key symbols are `latent_entropy_decl`, `get_random_const()`, `handle_latent_entropy_attribute()`, `latent_entropy_gate()`, `latent_entropy_execute()`, and the generated GIMPLE pass inserted before `"optimized"`. It depends on GCC tree/GIMPLE construction, GCC callbacks for attributes and unit start, and either `-frandom-seed` or `/dev/urandom`; integration is via `PLUGIN_START_UNIT`, `PLUGIN_REGISTER_GGC_ROOTS`, `PLUGIN_PASS_MANAGER_SETUP`, and `PLUGIN_ATTRIBUTES`. Risks are build-environment sensitivity (`/dev/urandom` open/read are asserted), symbol discovery by raw name `"latent_entropy"`, and many assumptions about integer sizes and CFG shape.
