## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR3_*` PHY lane digital RX/TX control/status registers. The visible content is data-only preprocessor metadata: no functions, structs, includes, or executable logic appear in this slice.

Important symbol families include:

- `C20_PHY_CR3_RAWLANEAON2_DIG_RX_*`: RX startup/continuous calibration, adaptation, fast flags, VDAC/IDAC offsets, signal detect, DCC/IQ calibration banks, adaptation result banks, CDR detector controls, RX override/input/output fields.
- `C20_PHY_CR3_RAWLANEAON3_DIG_TX_*`: TX firmware state, memory breakpoint, SRAM recovery, CCA counters, startup/continuous algorithm controls, fast flags, lane mode, TX disable, DCC calibration for MPLLA/MPLLB, calibration done flags, TX DCC code fields.
- `C20_PHY_CR3_RAWLANEAON3_DIG_RX_*`: largely mirrors the RAWLANEAON2 RX field set for lane AON3.
- `C20_PHY_CR3_LANEX_DIG_ASIC_*`: generic lane ASIC override fields for loopback, TX clock/reset/invert/data/request/power-state/rate/width/MPLL selection, RX detect request, and early fields of TX override input 2.

The naming convention is consistent: each register field has a `__FIELD__SHIFT` constant and a matching `__FIELD_MASK`. Masks are 16-bit-oriented values with `L` suffixes, often reserving upper bits via `RESERVED_*` masks. Multi-field registers commonly split low/high bytes, for example `CM_VAL` at shift `0x0` with mask `0x00FFL` and `DIFF_VAL` at shift `0x8` with mask `0xFF00L`.

Dependencies are implicit: this header is meant to be consumed by AMD DRM/DCN register access code that composes values using masks and shifts. The chunk itself depends only on the C preprocessor. It likely pairs with address headers or register access macros elsewhere, but those are not visible here.

Integration role: these constants provide the ABI-like hardware contract between driver code and DCN PHY registers. They let driver code safely read, write, mask, and shift hardware register fields for RX/TX calibration, adaptation, signal detection, CDR behavior, lane mode overrides, DCC state, and PHY power/control sequencing.

Risks and caveats:

- This is hardware-definition data; incorrect masks or shifts can silently corrupt adjacent bitfields or reserved bits.
- Many fields are duplicated across lanes/banks, so copy-generation errors are plausible and hard to spot manually.
- Reserved masks are explicit; write paths should preserve or avoid reserved bits unless hardware documentation says otherwise.
- The chunk begins mid-line (`ine ...`), so the first visible macro may be truncated from an earlier `#define`.
- The chunk ends mid-symbol at `C20_PHY_CR3_LANEX_DIG_ASIC_`, so the final register definition is incomplete in this view.

Study notes: focus on the repeated register schema rather than memorizing every macro. Banked calibration patterns recur for banks `0..3`, with “full/half” and “CM/DIFF” subfields. RX adaptation has separate startup-skip controls, continuous-skip controls, result/status fields, and override paths. TX has parallel DCC calibration controls for MPLLA/MPLLB and lane-level override controls. These headers are best validated against the authoritative register spec or generator output, not by hand-editing.
