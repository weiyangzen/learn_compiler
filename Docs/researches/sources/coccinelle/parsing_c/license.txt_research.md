# Research: sources/coccinelle/parsing_c/license.txt

## Purpose
This file carries the GNU General Public License version 2 text for the parsing subsystem. Its role is legal rather than executable: it defines redistribution, modification, source-availability, and warranty terms for the covered code.

## Important APIs/Data Structures
- There are no runtime APIs or program data structures.
- The substantive structure is the GPLv2 section layout: preamble plus numbered terms covering copying, modification, source distribution, termination, and warranty disclaimers.

## Control Flow
- There is no execution flow.
- The practical workflow is compliance-oriented: distributors and modifiers of the parser code are expected to follow the GPLv2 conditions described in this file.

## Dependencies
- No code dependencies.
- The text is referenced indirectly by many source-file headers that say to "see `license.txt`" for details.

## Integration Points
- Source files in this directory cite the license file in their comment headers, so it anchors the legal status of the implementation.
- Build systems or release packaging may include this file to satisfy license distribution obligations.

## Risks
- The main risk is operational rather than technical: omitting or misapplying this license text during redistribution could create compliance problems.
- Because it is plain text, there is no automated enforcement in the parser code itself.

## Test/Build Signals
- No tests or build hooks are present.
- The strongest signal is repeated source-header linkage from the `.ml` and `.mli` files in this subset.
