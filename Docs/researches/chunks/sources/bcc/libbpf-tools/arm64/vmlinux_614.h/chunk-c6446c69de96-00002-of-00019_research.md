## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

This chunk is auto-generated enum data from a `vmlinux`-style kernel header snapshot, not handwritten libbpf tool logic. The visible content is dominated by large anonymous-enum expansions for SoC pinmux/pinctrl constants, with suffixes like `___2` … `___9` that appear to disambiguate otherwise-colliding enum/member names across multiple pin-controller descriptions.

Purpose in this chunk:
- Provide compile-time numeric IDs for pin data slots, mux functions, and pin marks exported from kernel BTF/C types.
- Preserve kernel ABI naming exactly enough for BPF-side C code to reference these symbols if needed.
- Encode multiple SoC/peripheral pinmux tables: `PINMUX_DATA_BEGIN/END`, `PINMUX_FUNCTION_BEGIN/END`, `PINMUX_MARK_BEGIN/END`, `GP_*_DATA`, `GP_*_FN`, `FN_*`, and `*_MARK`.

Important visible symbol families:
- `GP_*_DATA*` / `GP_*_FN*`: GPIO pin indices and function-selector slots.
- `FN_*`: muxable peripheral functions such as `MSIOF*`, `SCIF/HSCIF`, `I2C/SCL/SDA`, `PWM*`, `CAN/CANFD`, `AVB/TSN`, `QSPI/RPC`, `MMC/SD`, `USB*_PWEN/OVC`, `VI4/VI5`, `DU_*`, `RIF*`, `SSI_*`.
- `*_MARK`: board/pinmux mark constants paired with the function enums.
- `SEL_*`: selector enums for alternate-routing choices, e.g. `SEL_MSIOF*`, `SEL_I2C*`, `SEL_PWM*`, `SEL_IRQ_*`, `SEL_TIMER_*`, `SEL_SCIF*`, `SEL_CAN*`.

Dependencies and integration role:
- Depends on the kernel’s exported type/enum universe; this header is effectively a frozen kernel ABI description for whichever arm64 kernel build produced it.
- In libbpf-tools, such a header is typically included so BPF programs can compile against kernel-defined layouts/constants without needing local kernel headers.
- This chunk specifically surfaces low-level SoC pinctrl enum state; it matters only if some BPF code or helper logic references these constants or types.

Risks:
- Extremely version-specific: numeric values are ABI snapshots and can drift across kernels or SoC configs.
- High regeneration sensitivity: manual edits would be unsafe and likely overwritten.
- Large repeated enum spaces increase noise and make grepping harder; suffixes like `___2`/`___3` reduce readability and signal generator collision handling.
- If BPF code depends on these exact enum names/values, portability across kernels is weak.

Study notes:
- Treat this file as generated data, not design documentation.
- For understanding actual runtime use, search callers that reference `PINMUX_*`, `FN_*`, `*_MARK`, or specific peripheral names.
- The repeated blocks suggest multiple independent pinctrl enum tables were imported wholesale; the suffixes are the main clue that this came from automated extraction rather than maintained source.
