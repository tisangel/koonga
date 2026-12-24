# PONS word-by-word audit

This file records individual German–Greek headword checks against the public PONS German–Greek online dictionary. It is an audit log, not a copied dictionary export. Only concise headword equivalents and grammatical facts are recorded; PONS example sentences and editorial explanations are not reproduced.

## Scope and status

- Target: every headword in the 1,000-word core deck and the 1,000-word Everyday B1 deck.
- Status: **in progress**. This initial batch is not a complete audit.
- A headword is marked verified only when a PONS result for that specific lemma and relevant sense has been inspected.
- Where a word has multiple senses, the app's intended learning context must be considered; a single gloss is not treated as universally interchangeable.
- PONS not-found/search-index results are not treated as proof that a word is absent from PONS.

## Verified entries

| Deck | German headword | Current Greek | PONS check | Decision |
|---|---|---|---|---|
| Everyday B1 | freie Stelle (die) | κενή θέση | PONS lists *eine freie Stelle* as *μια κενή θέση*. | Keep translation. |
| Everyday B1 | Miete (die) | ενοίκιο | PONS lists *Miete* as *ενοίκιο* (feminine noun; plural *Mieten*). | Keep translation and noun metadata. |
| Everyday B1 | kündigen | παραιτούμαι | PONS distinguishes the employee's act of resigning (*παραιτούμαι*) from an employer dismissing someone and from terminating a contract. | Keep current gloss for the intended employee-resignation sense; this word needs a context note / accepted sense handling. |

## PONS references

- [PONS: freie Stelle / frei](https://de.pons.com/übersetzung/deutsch-griechisch/frei)
- [PONS: Miete / mieten](https://de.pons.com/übersetzung/deutsch-griechisch/mieten)
- [PONS: kündigen](https://de.pons.com/übersetzung/deutsch-griechisch/gekündigt)

## Next audit batches

Continue through all 1,000 core headwords and all 1,000 B1 headwords. Update a card only when the PONS evidence supports a better context-appropriate translation or grammatical correction. Keep the existing examples unless independently authored corrections are needed; do not copy PONS example sentences.
