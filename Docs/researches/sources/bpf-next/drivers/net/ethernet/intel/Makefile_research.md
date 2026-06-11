# Research: sources/bpf-next/drivers/net/ethernet/intel/Makefile

Source group: `group-002475-e9214b8c0c86`
Grouped report: `Docs/researches/groups/group-002475-e9214b8c0c86_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/Makefile`
Purpose: build manifest for Intel Ethernet drivers. It maps Kconfig symbols to subdirectories or objects compiled under `drivers/net/ethernet/intel/`.

Important symbols/configuration:
- Shared components: `obj-$(CONFIG_LIBETH) += libeth/`, `obj-y += libie/`.
- Driver mappings: `E100 -> e100.o`; most others map to directories (`e1000/`, `e1000e/`, `igb/`, `igc/`, `igbvf/`, `ixgbe/`, `ixgbevf/`, `i40e/`, `iavf/`, `fm10k/`, `ice/`, `idpf/`).

Dependencies/integration:
- Reflects the Kconfig namespace directly; build activation depends on those symbols being enabled.
- `libie/` is unconditional (`obj-y`), so its code is always built inside this subtree, unlike `libeth/`.

Risks:
- The unconditional `libie/` means it is part of the build regardless of individual Intel NIC selections; changes there have wider impact than per-driver directories.
- Symbol-to-directory mapping hides the `I40EVF` to `IAVF` naming transition at build time: the Makefile keys off `CONFIG_IAVF`, not `CONFIG_I40EVF`.

Study notes:
- Use alongside `Kconfig`: Kconfig explains when a symbol exists; this Makefile shows what source tree it activates.
- Good quick index for locating the actual implementation directory for a given Intel driver symbol.
