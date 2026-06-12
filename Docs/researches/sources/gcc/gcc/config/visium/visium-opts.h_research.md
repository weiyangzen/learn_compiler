# Research: sources/gcc/gcc/config/visium/visium-opts.h

## Purpose
This header defines the Visium processor selector enum used by option handling and machine-description CPU attributes.

## Important APIs/data structures
- `enum processor_type`
- `PROCESSOR_GR5`
- `PROCESSOR_GR6`

## Control flow
- The file only declares the processor enumeration.
- Comments state the enum values must match the `cpu` attribute values in `visium.md`, so option parsing and machine-description scheduling/alternative selection depend on this exact ordering.

## Dependencies
- Depends on the Visium option parser and machine description using the same numeric convention.
- Included wherever backend code needs to branch on the selected processor.

## Integration points
- Bridges command-line option state to machine-description attributes.
- Likely consumed by hazard handling and pass behavior associated with GR5 vs. GR6 implementations.

## Risks
- Reordering or renumbering the enum without updating the machine description would silently desynchronize processor selection.
- The file is small but configuration-critical.

## Test/build signals
- Build-time checks are minimal unless some code assumes missing enum values.
- Validation should confirm CPU-specific code paths and attributes still select the intended GR5 or GR6 behavior after rebuild.
