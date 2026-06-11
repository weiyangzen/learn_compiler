# Research: sources/bpf-next/mm/numa_emulation.c

Source group: `group-004012-ef20525cfc25`
Grouped report: `Docs/researches/groups/group-004012-ef20525cfc25_research.md`

## `sources/bpf-next/mm/numa_emulation.c`
Purpose: implements `numa=fake` boot-time NUMA emulation by rewriting physical NUMA memory descriptions into synthetic nodes and rebuilding related mappings/distances.

Important symbols/configuration:
- Command-line state: `emu_cmdline`, parser entry `numa_emu_cmdline()`.
- Physical-to-emulated tracking: `emu_nid_to_phys[MAX_NUMNODES]`.
- Core splitters:
  - `split_nodes_interleave()` for “split RAM into N fake nodes”.
  - `split_nodes_size_interleave()` / `_uniform()` for fixed-size or per-physical-node uniform splits.
- Block constructor: `emu_setup_memblk()`.
- Finalizer: `numa_emulation()` updates `numa_meminfo`, CPU-to-node mapping, PXM maps, and distance table.
- Config/arch coupling: includes `asm/numa.h`, `acpi/acpi_numa.h`; CPU mask maintenance differs under `CONFIG_DEBUG_PER_CPU_MAPS`.

Dependencies/integration role:
- Operates on `struct numa_meminfo` and mutates parsed topology before normal NUMA registration.
- Uses `absent_pages_in_range()` and `mem_hole_size()` to avoid counting holes as usable capacity.
- Calls `fix_pxm_node_maps()`, `numa_emu_update_cpu_to_node()`, `numa_set_distance()`, `numa_reset_distance()` to propagate the emulated topology.

Risks:
- Several failure paths disable emulation entirely and revert to identity mapping; emulation is best-effort.
- Split logic must respect `FAKE_NODE_MIN_SIZE`, DMA32 boundary handling, and holes; off-by-one/capacity errors would distort topology.
- Distance table parsing can consume optional `:` suffix distances from `emu_cmdline`; malformed or underspecified values fall back to physical distances/defaults.

Study notes:
- Focus on `numa_emulation()` plus the three split helpers; that is the full emulation pipeline.
- The design preserves physical distance semantics by mapping fake nodes back to source physical nodes through `emu_nid_to_phys`.
