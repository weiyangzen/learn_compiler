# Research: sources/cmake/Source/CursesDialog/form/fld_pad.c

## Purpose
Controls the printable pad character used to fill unused field space in the bundled form library.

## Important APIs/Data Structures
The file provides `set_field_pad(FIELD*, int ch)` and `field_pad(const FIELD*)`. The setter validates `isprint((unsigned char) ch)` and refreshes field attributes if the pad character changed.

## Control Flow
`set_field_pad(...)` normalizes the field, validates the character, updates `field->pad` on change, and calls `_nc_Synchronize_Attributes(...)`. `field_pad(...)` returns the stored pad character directly.

## Dependencies
Depends on `form.priv.h`, `isprint`, and the internal attribute-synchronization routine. The chosen pad character is also used by `frm_data.c` when detecting off-screen content.

## Integration Points
Any field rendering code uses this setting to determine visual fill and trailing-space semantics. Data-inspection helpers and display synchronization both rely on it remaining coherent.

## Risks
Changing the pad character affects both rendering and heuristics that scan for meaningful content, so non-space pads can have wider consequences. The printable-character restriction avoids some issues but not all unusual display choices.

## Test/Build Signals
Runtime validation should include changing the pad character and confirming both display behavior and `data_ahead` scanning still behave sensibly. Build impact is minimal.
