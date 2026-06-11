# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ull-pinfunc.h

Source group: `group-000689-da187e094979`
Grouped report: `Docs/researches/groups/group-000689-da187e094979_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ull-pinfunc.h`
Purpose: i.MX6ULL extension layer over the i.MX6UL base table. It imports `imx6ul-pinfunc.h`, then patches shared definitions and adds 6ULL-only mux options.

Important symbols/configuration: the first block explicitly `#undef`s and redefines several inherited UART5-related macros, changing their `input_val` selections. The second block adds new `MX6ULL_PAD_...` macros for i.MX6ULL-only functions, notably EPDC mappings on ENET/LCD pads and ESAI mappings on CSI pads, mostly using mux mode `0x9`.

Dependencies: hard dependency on `#include "imx6ul-pinfunc.h"`. Consumers therefore get the full i.MX6UL table plus these deltas in one namespace.

Integration role: this is the compatibility shim for 6ULL boards: reuse the 6UL definitions where identical, override where the silicon routing differs, and expose new peripherals only present on 6ULL.

Risks: macro override ordering matters. Any consumer that includes the base header directly instead of this one will miss the corrected UART5 daisy values and all 6ULL-only signals. The mixed `MX6UL_...` and `MX6ULL_...` naming is intentional here but easy to misuse during review.

Study notes: the key thing to learn is the delta model. First inspect the `#undef` section for behavioral differences versus 6UL, then scan the `MX6ULL_` additions to see what hardware blocks 6ULL adds over the base part.
