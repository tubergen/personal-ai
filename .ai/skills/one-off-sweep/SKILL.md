---
name: one-off-sweep
description: Brian's pattern for clearing single-use email out of Gmail - sign-in links, 2FA codes, verifications, Docusign completed notices, trip mail for flights, trains and hotel stays already past (Amtrak, United, hotel pre-arrival notes, Expedia hotel messages), order confirmations and shipping notices, privacy-policy and terms-of-service update notices. List, wait for his ok, archive. No unsubscribing. Use when he asks for a one-off sweep.
---

# One-off sweep (Brian's default)

Account: brian.tubergen@gmail.com.

## What it means

Mail that had a purpose for about 60 seconds and is dead weight after: it was never meant to be kept, and there's nothing to unsubscribe from.

- sign-in / magic links ("Sign in to Grok Bot")
- 2FA and one-time codes, OTPs
- email verification / confirm-your-address
- password reset links
- device or new-login approval prompts
- "your code is 123456"
- Docusign "Completed" notices (dse_*@docusign.net, "Completed: Complete with Docusign: ...")

- trip mail for a flight, train, or hotel stay that is already over - pre-trip and trip-day logistics that are useless once the trip has happened. Examples:
  - anything from Amtrak (no-reply@acn.amtrak.com "Boarding Location Details", Amtrak@e-mail.amtrak.com "Get ready for your trip to ...")
  - airline trip prep (United notifications@united.com "What to know about your trip to ...", "Preorder your meal for your flight to ...")
  - hotel pre-arrival and check-in notes (Four Seasons "your upcoming stay is almost here" / "help us make your arrival seamless", Genji Kyoto "Pre-Arrival Email", Marriott "Check-In Instructions for ...")
  - Expedia "<hotel> sent you a message" (expedia@eg.expedia.com, reservations_*@chat.expedia.com)

  Only once the trip or stay has ended (his rule, Nov 2026 - it used to cover Amtrak only). Mail for a trip still ahead or in progress stays in the inbox. Booking confirmations, itineraries and e-tickets are not this and stay put; receipts with a charge line are payments-sweep territory

- order confirmations and shipping/delivery notices ("Your order is confirmed - #8S.QLSJ.VWZU", "We've received your Eight Sleep order", "your order has shipped") - the order lives in the vendor account; the email is dead weight once it arrives. Eight Sleep is the example. Receipts with a charge line are payments-sweep territory, not this

- privacy policy / terms of service / legal-terms update notices ("We've updated our Terms of Use", "Updates to X's Privacy Statement") - read-once legal notices from vendors he uses; CVS, Asana, and Google/YouTube payment-terms notices are the examples

- appointment confirmations and reminders for an appointment that has already happened (Fellow Barber "Your upcoming appointment ...", Acuity "New Appointment" / "Appointment Reminder", cal.com "30 Min Meeting between ..."), including ones superseded by a reschedule. His rule, Dec 2026: "we can pretty much always archive this". An appointment still ahead stays in the inbox. Exception: a confirmation that carries something he may still need after the date (post-op or aftercare instructions, attached forms) - list it separately and let him decide

- calendar invites and acceptances for an event that is already over ("Accepted: ... @ Wed Nov 25, 2026 ...", "Invitation: ... @ ...", "Accept: ...", "Appointment booked: ..."). Same rule, Dec 2026 - pretty much always archive. Invites for events still ahead stay put

- building notices for something that has already happened - maintenance visits, fire drills, water shut-offs and the like from his building's management (Tristar, `@tristareq.com`, "80 Fourth Avenue ..." subjects such as "HVAC bi-monthly maintenance, Thursday October 22nd" or "GCS Fire Drill, 1:45pm, TODAY"). Always archive once the date has passed, no need to ask (his rule, Dec 2026); just report the count. A notice for a date still ahead stays in the inbox. Rent and payment mail for the building (ClickPay) is not this

His example: "Sign in to Grok Bot".

## What to leave alone

- security *alerts* about something that happened (new sign-in detected, password changed, suspicious activity) - those are a record, not a one-time token
- account recovery mail tied to something in progress
- anything with a code he might still need: if it arrived in the last hour or two, leave it and say why

## The flow

1. Scope to `in:inbox` unless he says otherwise.
2. List every match: sender + subject + date. Group repeats from the same service with a count instead of listing each.
3. **Wait for his explicit ok before archiving.**
4. On his go: remove INBOX in one batch. No label. Report the count.

Never unsubscribe from anything in this sweep - these are transactional and he wants them to keep arriving.

## Related

marketing-sweep (promotional mail, does unsubscribe), payments-sweep (money mail, labels 4_Payments), junk-filter (recurring sender to auto-file).
