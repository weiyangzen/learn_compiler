# Chunk Research: chunk_327c7b8289a2_0002

Source path: `sources/linux/include/linux/mfd/wm8994/registers.h`
Line range: 4380-4817

## Scope

This chunk is the final register-field definition slice of `registers.h`. It begins with the trailing `SPKMODE_PU` pull-control shift/width macros from `R1825 (0x721) - Pull Control (2)`, then defines WM8994 interrupt status, raw status, mask, global interrupt mask, and debounce bitfields. The last portion switches to WM8958-specific DSP2 and MBC field macros, then closes the header guard with `#endif`.

The file contains no functions, structs, enums, or executable code in this range. Its API surface is a set of C preprocessor constants consumed by MFD interrupt handling and ASoC codec/DSP control code.

## APIs And Data

- `WM8994_SPKMODE_PU_SHIFT` and `WM8994_SPKMODE_PU_WIDTH` complete the `SPKMODE_PU` field definition from the preceding chunk; the value and mask macros are outside this line range.
- `R1840 (0x730) - Interrupt Status 1` defines latched GPIO interrupt bits `WM8994_GP1_EINT` through `WM8994_GP11_EINT`, with matching `_MASK`, `_SHIFT`, and `_WIDTH` forms. GPIO bits occupy positions 0-10.
- `R1841 (0x731) - Interrupt Status 2` defines latched non-GPIO interrupt bits for thermal shutdown/warning, microphone detect/short, FLL lock, SRC lock, DRC signal detect, FIFO error, write-sequencer done, and DC servo done. Each bit has value, mask, shift, and width macros.
- `R1842 (0x732) - Interrupt Raw Status 2` mirrors the status-2 events as raw status macros using `_STS` names instead of `_EINT`, without a visible raw-status-1 GPIO register in this chunk.
- `R1848 (0x738) - Interrupt Status 1 Mask` mirrors the GPIO interrupt bits using `WM8994_IM_GP*_EINT` macros for masking individual GPIO interrupt sources.
- `R1849 (0x739) - Interrupt Status 2 Mask` mirrors the status-2 interrupt bits using `WM8994_IM_*_EINT` macros for masking non-GPIO sources.
- `R1856 (0x740) - Interrupt Control` defines `WM8994_IM_IRQ` as bit 0, the top-level interrupt mask/control bit.
- `R1864 (0x748) - IRQ Debounce` defines debounce enable bits for thermal warning/shutdown and microphone detect/short events.
- `R2304 (0x900) - DSP2_Program` defines `WM8958_DSP2_ENA`, the DSP2 program-enable bit.
- `R2305 (0x901) - DSP2_Config` defines `WM8958_MBC_SEL` as a two-bit field in bits 5:4 and `WM8958_MBC_ENA` as bit 0.
- `R2560` through `R2565` define full-width and split-field DSP2 metadata registers for magic number, release date/time, major/minor version, and build version.
- `R2573 (0xA0D) - DSP2_ExecControl` defines DSP2 run/stop command bits: `WM8958_DSP2_RUN`, `RUNR`, `STOP`, `STOPI`, `STOPS`, and `STOPC`.

## Control Flow

There is no local control flow because this is a macro-only header chunk. Runtime behavior emerges in consumers that include this header:

- Interrupt control code can read status registers, mask with the `_EINT` constants, acknowledge by writing status bits, and configure masks using the matching `IM_*` definitions.
- Raw status consumers can inspect the `_STS` definitions for level/current-event state independent of the latched status-2 register.
- Debounce consumers can update `R1864` with `*_DB` bits to filter selected thermal and microphone events.
- DSP2 control consumers enable DSP2 with `WM8958_DSP2_ENA`, select an MBC path with `WM8958_MBC_SEL_SHIFT` and `WM8958_MBC_SEL_MASK`, enable MBC processing with `WM8958_MBC_ENA`, and command DSP execution through `WM8958_DSP2_EXECCONTROL` bits such as `WM8958_DSP2_RUNR` and `WM8958_DSP2_STOP`.

## State And Data Effects

- The macros themselves have no state and no side effects.
- When used with regmap or ASoC register helpers, these constants target 16-bit codec register fields. Most fields in this chunk are single-bit flags, with `WM8958_MBC_SEL` as a two-bit selector and several DSP2 version/date registers exposing 8-bit or 16-bit fields.
- Interrupt state represented here is split into latched status (`*_EINT`), raw status (`*_STS` for status register 2 only in this chunk), individual interrupt masks (`IM_*`), top-level IRQ masking (`IM_IRQ`), and debounce enables (`*_DB`).
- DSP state represented here includes program enable, MBC routing/enable, firmware metadata, and execution command bits; the actual DSP firmware/configuration memory ranges continue outside this chunk via register-address macros and later field definitions elsewhere in the file.

## Dependencies

- This chunk depends on earlier register-address macros in the same header, including `WM8994_INTERRUPT_STATUS_1`, `WM8994_INTERRUPT_STATUS_2`, `WM8994_INTERRUPT_RAW_STATUS_2`, `WM8994_INTERRUPT_STATUS_1_MASK`, `WM8994_INTERRUPT_STATUS_2_MASK`, `WM8994_INTERRUPT_CONTROL`, `WM8994_IRQ_DEBOUNCE`, `WM8958_DSP2_PROGRAM`, `WM8958_DSP2_CONFIG`, and `WM8958_DSP2_EXECCONTROL`.
- `sources/linux/drivers/mfd/wm8994-irq.c` consumes the interrupt status macros in its `regmap_irq` table. The visible table maps status-2 events with `.reg_offset = 1` and GPIO events to status register 1 masks, then configures `status_base`, `mask_base`, and `ack_base` from register-address macros outside this chunk.
- `sources/linux/sound/soc/codecs/wm8958-dsp2.c` consumes the DSP2 and MBC macros when loading firmware, enabling DSP2, selecting the active path, running the DSP with `WM8958_DSP2_RUNR`, disabling MBC with `WM8958_MBC_ENA`, stopping with `WM8958_DSP2_STOP`, and clearing `WM8958_DSP2_ENA`.
- The macros assume the codec register access layer preserves unrelated bits by using masks with update helpers such as `snd_soc_component_update_bits()` or equivalent regmap operations.
- Naming and bit layout are generated-style and align with the rest of `registers.h`; consumers rely on the consistent value/mask/shift/width quartet pattern.

## Risks And Invariants

- The interrupt status, mask, and debounce definitions must remain bit-for-bit aligned with the hardware datasheet and with `wm8994-irq.c`'s regmap register offsets. A wrong bit value can route, mask, or acknowledge the wrong interrupt source.
- `R1840` and `R1848` define GPIO bits 1-11 in bit positions 0-10. Any consumer constructing GPIO numbers must account for the off-by-one naming convention between GPIO labels and bit positions.
- In `wm8994-irq.c`, the visible table entry for `WM8994_IRQ_GPIO(9)` uses `WM8994_GP8_EINT`; this chunk defines a distinct `WM8994_GP9_EINT` at bit 8. That mismatch is outside this header chunk but is a visible consumer risk for merged analysis.
- Raw status macros are present only for interrupt status 2 in this line range. Consumers needing raw GPIO status must be resolved in adjacent chunks or hardware documentation.
- The top-level `WM8994_IM_IRQ` mask is only one bit. Confusing it with per-source `WM8994_IM_*_EINT` masks would disable or enable broader interrupt delivery than intended.
- DSP2 execution bits are command/status-looking names packed into one register. Consumers should use the documented run/stop command bits rather than treating all bits as stable state flags.
- `WM8958_MBC_SEL` is a two-bit field at bits 5:4. Callers must shift path values with `WM8958_MBC_SEL_SHIFT` and mask them with `WM8958_MBC_SEL_MASK` to avoid corrupting adjacent config bits.
- This chunk ends with the header guard close. Any attempt to add further macros after line 4817 would place them outside the guard unless the surrounding file structure is changed.

## Unresolved Cross-Chunk References

- The opening `SPKMODE_PU` value and mask macros are in the preceding line range; this chunk only contains its shift and width.
- Register address definitions for all commented registers are earlier in `registers.h`; this chunk provides fields but not the symbolic register addresses.
- The full interrupt number enumeration, IRQ domain setup, and all interrupt consumers are outside this chunk. Only a partial consumer relationship is visible through `wm8994-irq.c`.
- Raw status register 1, if present, is outside this range; only raw status 2 field definitions are visible here.
- DSP2 firmware memory/register definitions beyond `R2573`, including many `WM8958_DSP2_*` addresses listed earlier in the header, are outside this range.
- Hardware semantics such as write-one-to-clear behavior, debounce timing, and exact DSP2 command sequencing are not encoded in the macros and must be resolved from drivers or datasheet-backed chunks.
