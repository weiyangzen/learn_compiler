# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000_pcie.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000_pcie.c`
- Purpose: PCIe transport backend for the generic NFP CPP layer. It multiplexes limited PCI BARs into CPP windows, exposes area-based mapped access, and provides explicit transaction support for accesses BAR mappings cannot satisfy.
- Important symbols/configuration: register-field macros for PCIe BAR CSRs; `struct nfp_bar` tracks per-slice BAR config, aperture, mapping, and refcount; `struct nfp6000_pcie` owns BAR state, reserved CSR/EM/explicit mappings, and explicit transaction pools; `compute_bar()`, `matching_bar()`, `nfp_alloc_bar()` implement BAR fitting/reuse/reconfiguration; `enable_bars()` reserves BAR0 slices for MSI-X SRAM, XPB, and explicit groups; `nfp6000_pcie_ops` binds this file into `struct nfp_cpp_operations`.
- Dependencies/integration: depends on Linux PCI/IOMEM APIs, `nfp_cpp.h` area/explicit contracts, `nfp_dev_info` chip parameters, and NFP6000 target/action constants. `nfp_cpp_from_nfp6000_pcie()` is the entry point used to instantiate a generic CPP bus from a PCI function.
- Risks: BAR allocation is concurrency-heavy and correctness depends on `bar_lock`, atomic refcounts, and waitqueues staying consistent. Access width/alignment rules are subtle; misclassified MU or unaligned accesses fall back to explicit transactions. Device-ID branching changes CSR locations and explicit-group count, so unsupported/incorrect `dev_info` or PCI IDs would break the transport.
- Study notes: this is the core transport implementation; read it together with `nfp_cppcore.c`, `nfp_cpplib.c`, and `nfp_target.c` to understand how a logical CPP access becomes a BAR or explicit PCIe transaction.
