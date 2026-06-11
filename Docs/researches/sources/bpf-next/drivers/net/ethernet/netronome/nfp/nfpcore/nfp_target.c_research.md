# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_target.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_target.c`
- Purpose: decodes target/action/token/address combinations into supported CPP access widths and translates island-addressed CPP IDs into target-addressed IDs via IMB rules.
- Important symbols/configuration: target-specific push/pull decoders (`nfp6000_mu_*`, `nfp6000_nbi_*`, `nfp6000_cls()`, etc.); `nfp_target_pushpull()` returns read/write width capabilities; address-encoding helpers (`nfp_encode_basic()`, `nfp_encode_mu()`, `nfp_target_cpp()`) implement hardware IMB translation modes.
- Dependencies/integration: used by area initialization and generic area allocation to determine legal BAR widths and to translate island-local destinations before transport access.
- Risks: this is dense hardware-routing logic with many magic mode numbers and target-specific cases. Wrong translation would not fail obviously; it could target the wrong island or choose an illegal width.
- Study notes: essential reference for why certain CPP IDs map as 32-bit only, 64-bit only, or require special MU locality handling.
