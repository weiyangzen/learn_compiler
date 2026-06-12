# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/uninit-CWE-457-examples.c

## Purpose
Examples adapted from https://cwe.mitre.org/data/definitions/457.html which states "Copyright © 2006–2022, The MITRE Corporation. CWE, CWSS, CWRAF, and the CWE logo are trademarks of The MITRE Corporation." and which has this on: https://cwe.mitre.org/about/termsofuse.html Terms of Use CWE™ is free to use by any organization or individual for any research, development, and/or commercial purposes, per these CWE Terms of Use. The MITRE Corporation ("MITRE") has copyrighted the CWE List, Top 25, CWSS, and CWRAF for the benefit of the community in order to ensure each remains a free and open standard, as well as to legally protect the ongoing use of it and any resulting content by government, vendors, and/or users. CWE is a trademark of MITRE. Please contact cwe@mitre.org if you require further clarification on this issue. LICENSE CWE Submissions: By submitting materials to The MITRE Corporation’s ("MITRE") Common Weakness Enumeration Program (CWE™), you hereby grant to MITRE a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license to use, reproduce, prepare derivative works of, publicly display, publicly perform, sublicense, and distribute your submitted materials and derivative works. Unless otherwise required by applicable law or agreed to in writing, it is understood that you are providing such materials on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied, including, without limitation, any warranties or conditions of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A PARTICULAR PURPOSE. CWE Usage: MITRE hereby grants you a non-exclusive, royalty-free license to use CWE for research, development, and commercial purposes. Any copy you make for such purposes is authorized on the condition that you reproduce MITRE’s copyright designation and this license in any such copy. DISCLAIMERS ALL DOCUMENTS AND THE INFORMATION CONTAINED IN THE CWE ARE PROVIDED ON AN "AS IS" BASIS AND THE CONTRIBUTOR, THE ORGANIZATION HE/SHE REPRESENTS OR IS SPONSORED BY (IF ANY), THE MITRE CORPORATION, ITS BOARD OF TRUSTEES, OFFICERS, AGENTS, AND EMPLOYEES, DISCLAIM ALL WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTY THAT THE USE OF THE INFORMATION THEREIN WILL NOT INFRINGE ANY RIGHTS OR ANY IMPLIED WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE CONTRIBUTOR, THE ORGANIZATION HE/SHE REPRESENTS OR IS SPONSORED BY (IF ANY), THE MITRE CORPORATION, ITS BOARD OF TRUSTEES, OFFICERS, AGENTS, AND EMPLOYEES BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE INFORMATION OR THE USE OR OTHER DEALINGS IN THE CWE. It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is decomposed across 4 helper/test functions.

## Important APIs/Data Structures
Functions under test: void example_2_fixed(int ctl, int i); void example_3_bad_code(int i, int err_val); void example_3_fix_a(int i, int err_val); void example_3_fix_b(int i, int err_val).

## Control Flow
Defines 4 function(s): example_2_fixed, example_3_bad_code, example_3_fix_a, example_3_fix_b. Observable branching/iteration constructs: if x3, switch x2.

## Dependencies
Headers included: <stdio.h>.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-message. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
Memory-lifetime modeling is central here, so analyzer or sanitizer changes can easily flip the expected result. Control-flow reshaping around `switch` statements can alter scope/lifetime semantics and invalidate the intended coverage. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Signal summary: warnings=2, errors=0, bogus-checks=0, messages=4, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
