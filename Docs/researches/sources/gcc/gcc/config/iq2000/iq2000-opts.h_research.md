# Research: sources/gcc/gcc/config/iq2000/iq2000-opts.h

## Purpose
This header defines the IQ2000 processor-tuning selector enum used by option handling and scheduler decisions for the Vitesse IQ2000 backend.

## Important APIs/Data Structures
Its only data structure is `enum processor_type`, with `PROCESSOR_DEFAULT`, `PROCESSOR_IQ2000`, and `PROCESSOR_IQ10`. That enum is the typed interface used by option-generated code and target tuning logic to represent selected CPUs.

## Control Flow
There is no runtime control flow in the file. Its effect is indirect: option parsing stores one of these enum values, and later backend code branches on that selection when choosing costs, attributes, or scheduling behavior.

## Dependencies
The header depends on generated or backend code that references `processor_type`; by itself it has no includes or helper functions. It is part of the option-definition boundary between `.opt` processing and the hand-written backend.

## Integration Points
Integration occurs through target option state and any backend code that maps parsed `-mtune` or `-mcpu` style settings onto scheduler or instruction-selection behavior. The enum gives those layers a shared symbolic vocabulary.

## Risks
This file is small but type-sensitive. Reordering or renaming enum values can silently desynchronize generated option code, machine description attributes, or switch statements that assume stable numeric meanings.

## Test/Build Signals
Build signals are straightforward: the backend must compile with no enum mismatches. Behavioral signals come from target option tests that verify the requested IQ2000 or IQ10 processor selection reaches the intended tuning path.
